### 基本流程

#### 1. 重新编译打包anaconda

##### 1.1 获取anaconda源文件
    $ git clone https://git.fedorahosted.org/git/anaconda.git -b rhel6-branch

##### 1.2 安装编译依赖
    $ yum install libtool $(grep ^BuildRequires: anaconda.spec.in | awk '{print $2}')
或者

    $ yum install libtool audit-libs-devel bzip2-devel device-mapper-devel e2fsprogs-devel elfutils-devel gtk2-devel intltool isomd5sum-devel libarchive-devel libX11-devel libXt-devel libXxf86misc-devel libblkid-devel libcurl-devel libnl-devel libselinux-devel libsepol-devel newt-devel pango-devel pykickstart python-devel rpm-devel slang-devel xmlto zlib-devel NetworkManager-devel NetworkManager-glib-devel dbus-devel system-config-keyboard iscsi-initiator-utils-devel s390utils-devel transifex-client

##### 1.3 预编译
在anaconda源码顶层目录

    $ ./autogen.sh
    $ ./configure

##### 1.4  安装配置Transifex
    # yum install transifex-client
（在 https://fedora.transifex.com 上建立帐号，在下面的tx init命令执行过程中，填入在transifex的帐号）

    $ tx init /tmp
    $ make po-pull

##### 1.5 编译
    $ make dist
    $ rpmbuild -tb anaconda-*.tar.bz
（anaconda-*.tar.bz对应anaconda实际的版本号，如anaconda-13.21.215.tar.bz2）

##### 1.6 获取anaconda-runtime
上一步中可以获取anaconda的rpm安装包，为了不影响当前工作主机的环境，可以将rpm解压缩获取anaconda-runtime。
准备工作目录，以$WORKING_DIR为例:

    $ mkdir -p $WORKING_DIR/anaconda-runtime
    $ cd $WORKING_DIR/anaconda-runtime
    $ rpm2cpio ~/rpmbuild/RPMS/anaconda-*.rpm | cpio -idmv

_（~/rpmbuild/RPMS/anaconda-*.rpm是生成的rpm包的路仅，在centos 6上默认的rpm打包时的环境变量%{_topdir}是用户主目录下的rpmbuild）

此时构建光盘要用到的工具都在$WORKING_DIR/anaconda-runtime/usr/lib/anaconda-runtime目录下，主要的工具为buildinstall。

#### 2. 准备ISO光盘内容

##### 2.1 准备软件包comps文件
    $ git@github.com:vstack/comps.git
    $ cd comps && make comps-ovirt.xml

##### 2.2 准备yum软件源配置文件
软件源来源于CentOS官方源、EPEL软件源、oVirt软件源（stable）、glusterfs软件源（stable）以及我们自己制作的RPM软件包。

其中前面4个在内网中有镜像，地址如下：

http://192.168.3.239/mirrors

我们自己的RPM软件包的地址：

http://192.168.3.159/eayunVirt/rpms/oVirt/6

由于几个软件源在RPM包上有重合，所以需要为软件源设置优先级。

yum软件源的优先级可以通过priorities插件来实现：
* 安装插件
    $ yum install yum-plugin-priorities
* 在repo配置文件中加上priority配置
    priority=N
    默认所有软件源的优先级均为99（即最低级），数值越小，优先级越高

下面是一份配置实例：

    [local-centos-base]
    name=Local CentOS Base
    baseurl=http://192.168.3.239/mirrors/CentOS/6.5/os/x86_64/
    gpgcheck=1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-6
    
    [local-centos-update]
    name=Local CentOS Updates
    baseurl=http://192.168.3.239/mirrors/CentOS/6.5/updates/x86_64/
    gpgcheck=1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-6

    [local-epel]
    name=Locale epel
    baseurl=http://192.168.3.239/mirrors/epel/6/x86_64/
    enabled=1
    gpgcheck=1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6

    [local-gluster]
    name=Locale Glusterfs Repo
    baseurl=http://192.168.3.239/mirrors/gluster/3.4.0/CentOS/epel-6Server/x86_64/
    enable=1
    gpgcheck=1
    priority=98

    [local-ovirt]
    name=Local oVirt Repo
    baseurl=http://192.168.3.239/mirrors/oVirt/3.3.4/rpm/EL/6/
    enable=1
    gpgcheck=0
    priority=98

    [EayunOS]
    name=EayunOS Repo
    baseurl=http://192.168.3.159/eayunVirt/rpms/oVirt/6/
    enable=1
    gpgcheck=0
    priority=97

##### 2.3准备ISO内容目录，下载RPM软件包
    $ mkdir -p iso_dir/Packages
    $ perl get_packages_list.pl coms/coms-ovirt.xml | xargs yumdownloader --resolve --destdir=iso_dir/Packages
说明：

get_packages_list.pl是一个perl脚本，作用是分析comps.xml文件，获取所有需要的RPM软件包名称，以列表的形式输出。这个perl脚本只是仿照原来的get_packages.pl一个练习，目前的功能其实用grep就可以了。

yumdownloader是用来下载RPM软件包的，会自动读取系统的yum repo配置文件，自动解决RPM依赖，也可以使用-c xxx.repo制定配置文件。

但是yumdownloader存在一个问题，即如果RPM软件包列表中依赖的软件包在当前系统已经安装，则不会完成下载。目前的解决的方法是：
* 在使用yumdownloader之前，首先移除系统的rpmdb目录（/var/lib/rpm）
    # mv -v /var/lib/rpm{,.bak}
* 如果软件源有变化，最好先尝试更新yum的metadata
    # yum clean metadata; yum makecache
* 调用yumdownloader命令，下载所有软件包（包括依赖）。然后还原系统的rpmdb
    # rm -rf /var/lib/rpm; mv /var/lib/rpm{.bak,}

**_这个方法比较ugly，继续尝试其他方案_**

##### 2.4 为ISO生成repodata
    $ cd iso_dir
    $ createrepo -g ../comps/comps-ovirt.xml .

#### 3. 执行buildinstall生成光盘其他内容
做成一张系统安装光盘，除了上述软件包目录以外，还需要一些额外的信息，如isolinux、内核和initrd等，这些都是通过anaconda-runtime目录下的buildinstall脚本生成的。
buildinstall用法：

    buildinstall --version <version> --brand <brand> --product <product> --release <comment> --final [--output outputdir] [--discs <discstring>] <root>

前面的选项根据实际情况制定，后面的root部分实际上指的是构建光盘所需要的RPM软件包对应的repo目录，而且可以写多个，如：
    $ buildinstall --version 4.0 --brand eayunos --product eayunOS --release 1 --final --output iso_dir iso_dir

在实例中--output的目录和软件包所在目录为同一个目录，好处是buildinstall执行成功之后，该目录就是一个完整ISO镜像需要的全部内容，可以直接使用mkisofs生成镜像。

#### 4. 生成ISO镜像
使用mkisofs命令生成镜像，该命令有一些固定选项，下面给出实例，对于需要调整的参数，请参阅命令手册页：

    $ mkisofs -q -r -R -J -T -no-emul-boot -boot-load-size 4 \
              -b isolinux/isolinux.bin -boot-info-table \
              -V $PRODUCT_NAME -A "$PRODUCT_NAME $DATESTRING $ARCH DVD" \
              -publisher "$PUBLISHER"  -p "$PUBLISHER" \
              -o $PRODUCT_NAME-$DATESTRING-$ARCH-DVD.iso ./$ISO_DATA_PATH

上述示例中，使用了不少shell变量，这些变量需要根据实际情况修改。
