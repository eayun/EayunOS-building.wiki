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
    （在https://fedora.transifex.com 建立帐号，在下面的tx init命令执行过程中，填入在transifex的帐号）
    $ tx init /tmp
    $ make po-pull

##### 1.5 编译
    $ make dist
    $ rpmbuild -tb anaconda-*.tar.bz
    （anaconda-*.tar.bz对应anaconda实际的版本号，如anaconda-13.21.215.tar.bz2）