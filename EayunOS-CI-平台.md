### 基本说明
EayunOS CI 平台主要由 FreeIPA 、Koji 、 Jenkins 组成。搭建此平台的目的主要是为了实现 EayunOS 产品开发工作的流程化和自动化。

目前前面提到的 3 个主要组件已经可以工作。在后续实际使用的过程中，可能会根据实际情况进行调整，Wiki 页面也会保持更新。

### 使用方法

#### 访问方式：
1. FreeIPA

    FreeIPA 通过 Web 访问即可，创建用户的过程中会直接和 FreeIPA Web 管理界面交互，后期基本可以不用访问。

    FreeIPA Web 访问地址：

    https://ipa-server.zhaochao.eayunos.eayun.com

2. Koji

    Koji 可以通过 Web 界面以及 CLI 命令行方式访问：

    * Web 界面

        https://koji.zhaochao.eayunos.eayun.com/koji

        Web 界面主要用于查看，基本上没有提供进行实际操作的接口。

    * CLI 命令行

        CLI 命令是 koji，所有在 Koji 中完成的任务都通过 koji 命令来发起。

3. Jenkins

    Jenkins 使用 Web 界面访问：

    https://192.168.3.239:9080

#### 账户
1. EayunOS CI 平台的用户登录认证集中到 FreeIPA 服务中完成；
2. 目前 ipa-server.zhaochao.eayunos.eayun.com 中 eayunos 用户具有创建用户的权限，大家可以自行创建用户；使用 FreeIPA 服务之前请阅读：

    [[FreeIPA 服务器的基本信息|FreeIPA服务器]]

3. FreeIPA 用户生成之后，需要在 https://ipa-server.zhaochao.eayunos.eayun.com 页面进行第一次登录，并且重新设置密码；
4. FreeIPA 中的用户密码策略，目前使用的是默认配置，如，最小长度为 8, 密码有效期为 90 天等，请注意自己的账户状态；
5. FreeIPA 用户生成之后，可以直接用于登录 Koji 和 Jenkins 服务：

    * Koji:

        1. 首先安装 koji 客户端 以及 kerberos 客户端

            ```
            # yum install koji krb5-workstation
            ```

        2. 修改 /etc/krb5.conf

            以 CentOS 7 为例：
            ```
            [logging]
            default = FILE:/var/log/krb5libs.log
            kdc = FILE:/var/log/krb5kdc.log
            admin_server = FILE:/var/log/kadmind.log

            [libdefaults]
            dns_lookup_realm = false
            ticket_lifetime = 24h
            renew_lifetime = 7d
            forwardable = true
            rdns = false
            default_realm = ZHAOCHAO.EAYUNOS.EAYUN.COM
            default_ccache_name = KEYRING:persistent:%{uid}

            [realms]
            # EXAMPLE.COM = {
            #  kdc = kerberos.example.com
            #  admin_server = kerberos.example.com
            # }
            ZHAOCHAO.EAYUNOS.EAYUN.COM = {
                kdc = ipa-server.zhaochao.eayunos.eayun.com
                admin_server = ipa-server.zhaochao.eayunos.eayun.com
            }

            [domain_realm]
            # .example.com = EXAMPLE.COM
            # example.com = EXAMPLE.COM
            .zhaochao.eayunos.eayun.com = ZHAOCHAO.EAYUNOS.EAYUN.COM
            zhaochao.eayunos.eayun.com = ZHAOCHAO.EAYUNOS.EAYUN.COM
            ```

        3. 修改 /etc/koji.conf

            ```
            [koji]

            ;configuration for koji cli tool

            ;;url of XMLRPC server
            ;server = http://127.0.0.1/kojihub
            server = http://koji.zhaochao.eayunos.eayun.com/kojihub

            ;;url of web interface
            ;weburl = http://127.0.0.1/koji
            weburl = http://koji.zhaochao.eayunos.eayun.com/koji

            ;;url of package download site
            ;topurl = http://127.0.0.1/kojifiles
            topurl = http://koji.zhaochao.eayunos.eayun.com/kojifiles

            ;path to the koji top directory
            topdir = /mnt/koji

            ;configuration for Kerberos authentication

            ;the service name of the principal being used by the hub
            ;krbservice = host

            ;;configuration for SSL authentication
            ;
            ;;client certificate
            ;cert = ~/.koji/client.crt
            ;
            ;;certificate of the CA that issued the client certificate
            ;ca = ~/.koji/clientca.crt
            ;
            ;;certificate of the CA that issued the HTTP server certificate
            ;serverca = ~/.koji/serverca.crt
            ```

        4. 获取 Kerberos ticket

            ```
            $ kinit xxx (填写自己的 FreeIPA 用户名）
            Password for xxx@ZHAOCHAO.EAYUNOS.EAYUN.COM:  （输入相应的密码）

            可以使用 klist 命令确认是否已经获取正确的 ticket
            $ klist
            ```

        5. 测试 koji 客户端是否可以正常登录

            ```
            $ koji moshimoshi
            ```

    * Jenkins

        在 Jenkins Web 界面直接使用 FreeIPA 用户名和密码登录即可。

#### Koji
##### Koji 基本使用
1. 查询 Koji 配置：

    查询 Koji 中 tag 、 target 、 package 等信息时，可以直接访问 Web 界面。获取 Kerberos ticket 之后，也可以使用 koji 命令行，如：
 
    ```
    $ koji list-targets
    $ koji list-tags
    $ koji list-pkgs --tag EayunOS-4-1
    ...
    ```

2. 测试构建软件包：

    要在 Koji 中构建软件包，该软件包应已经添加到相应的 tag 中去才可以。为了避免无谓的工作，`koji build` 提供了 `--scratch` 模式来进行测试。在 `--scratch` 模式下，可以直接对 src.rpm 以及 SCM 源进行构建，而不会干扰 Koji 正常的工作流程。`--scratch` 模式示例如下：

    ```
    $ koji build --scratch EayunOS-4-1 ovirt-node-plugin-hosted-engine-0.2.1-1.eayunos.4.1.src.rpm
    ```

3. 提交软件包构建任务

    当测试构建成功之后，可以将软件包加入到指定的 tag 中（该操作需要 Koji 管理员用户完成）：

    ```
    $ koji add-pkg EayunOS-4-1 ovirt-hosted-engine-setup
    ```

    然后提交构建任务：

    ```
    $ koji build EayunOS-4-1 ovirt-node-plugin-hosted-engine-0.2.1-1.eayunos.4.1.src.rpm
    ```

##### Koji 与 SCM 代码仓库结合
直接通过 SCM 代码仓库构建软件包，使得我们的工作流程能够串起来，但是 Koji 中对于如何使用 SCM 代码仓库做出了一些限制：

1. 首先配置 kojid 服务，允许从特定的 SCM 代码仓库构建软件包

    编辑 /etc/kojid/kojid.conf ：

    ```
    allowed_scms=github.com:/eayun/*:no
    ```

    如果允许多个 SCM 仓库（地址不同），不同仓库之间使用空格分隔。

    SCM 代码仓库的语法是：

    ```
    host:repository[:use_common[:source_cmd]]
    ```

    * `use_common` 表示，如果设置了该部分为 “false” 、“no” 、“off” 、“0” 其中之一，则 koji 从代码仓库克隆代码时不会自动切换到 `common/` 目录。相反如果设置了其他值，则 koji 克隆代码之后会首先切换到 `common/` 目录。

    * `source_cmd` 表示，koji 克隆代码之后，如何生成源代码压缩包，没有设置时使用默认的 `make sources`。使用其他命令时，如果命令由多个部分组成（如，命令和参数等），以逗号 `,` 分隔，如：

        ```
        allowed_scms=github.com:/eayun/:*:no:fedpkg,sources
        ```

    多个 SCM 仓库的例子：

    ```
    allowed_scms=github.com:/eayun/*:no github.com:/ovirt-china/*:no
    ```

    配置成功之后，需要重启 kojid 服务。

2. 准备 SCM 代码仓库

    上一小节中提过，默认情况下，koji 克隆代码之后，会首先执行 `make sources` 命令生成代码压缩包，已准备生成 src.rpm 。因此需要根据这一原则准备代码仓库（如果在 kojid 配置文件中配置了其他的 `source_cmd` ，则同样需要根据相应的要求准备代码仓库）：

    * SPEC 文件

        构建 RPM 软件包时，需要首先提供 SPEC 文件，该文件在 koji 克隆代码之后，必须存在（不能通过 make sources 生成）；

    * Makefile

        Makefile 里面必须包含一个名称为 `sources` 的目标，执行 `make sources` 命令之后，当前目录下需要生成一个和 SPEC 文件相匹配的源代码压缩包（对应 SPEC 文件的 `Source0` 参数）。

3. 测试通过 SCM 代码仓库构建

    测试构建还是通过前文说明过的 `koji build --scratch` 命令，只是后面直接使用 SCM 代码仓库的地址，如：

    ```
    koji build --scratch EayunOS-4-1 'git+https://github.com/eayun/EayunOS-building.git?packaging/ovirt-hosted-engine-setup#HEAD'
    ```

    koji 支持的 SCM 代码仓库的协议包括：

    ```
    cvs://， cvs+ssh://
    git://， git+http://， git+https://， git+rsync://， git+ssh://
    svn://， svn+http://， svn+https://， svn+ssh://
    ```

    SCM 代码仓库的 URL 地址格式如下：

    ```
    scheme://[user@]host/path/to/repo?path/to/module#revision_or_tag_identifier
    ```

    该格式中各部分的含义，可以参数前面的示例进行对应。

4. 正式构建

    测试构建成功之后，就可以将软件包名称加入到特定的 tag 之中，然后提交正式构建的任务。

#### 使用 Kerberos keytab
EayunOS CI 平台中账户相关的工作都有 FreeIPA 完成，手工完成的工作，可以通过 `kinit` 命令获取 ticket 并不会产生问题，但是一旦需要通过 Jenkins 自动化完成一些任务（比如，koji 构建软件包等）时，如何自动获取 Kerberos ticket 就需要通过 keytab 来完成了。

1. 获取 Kerberos keytab

    需要用的命令是 `ipa-getkeytab`，该命令由 `freeipa-client` 软件包提供，使用方法如下：

    ```
    # yum install freeipa-client
    $ ipa-getkeytab -s ipa-server.zhaochao.eayunos.eayun.com -p <your_freeipa_account>@ZHAOCHAO.EAYUNOS.EAYUN.COM -k /etc/krb5.keytab
    ```

    `ipa-getkeytab` 命令的参数说明如下：

    * `-s` 指定 FreeIPA 服务器的地址
    * `-p' 指定自己的 FreeIPA 账户
    * `-k` 指定 keytab 文件的绝对路径

    获取 keytab 时会要求输入自己的密码。

2. 使用 Kerberos keytab

    如果按照上面的示例使用默认的 keytab 文件（即 /etc/krb5.keytab），则下次需要获取 Kerberos ticket，可以直接执行：

    ```
    $ kinit -k <your_freeipa_account>
    ```

    此时不会要求输入密码，自动获取 Kerberos ticket。

    如果导出时没有使用默认的 keytab 文件，则执行 `kinit` 命令时需要指定 keytab 文件的绝对路径，如

    ```
    $ kinit -kt $HOME/my.keytab <your_freeipa_account>
    ```

3. keytab 对 FreeIPA 账户密码登录的影响

    keytab 是 Kerberos 系统另外一种认证的方式，提供了非交互式认证的可能，但是由于 Kerberos 系统对于用户认证信息设置了 KVNO 的属性（类似版本号），即每次更改用户密码或者导出 keytab 时都会更新 KVNO 数值，当数据发生变化时，原有的密码或者 keytab 将无法通过 Kerberos 认证。导致的情况是：

    * 生成 keytab 文件之后，如果从 FreeIPA Web 界面以密码方式登录会发现无法成功登录；
    * 同样如果在 FreeIPA 界面修改了自己的密码，下次使用 keytab 文件获取 Kerberos ticket 也会发生认证失败的情况。

    不过该特性并会影响的使用的使用，由于现在的 Web 服务以及 Web 浏览器基本支持 Kerberos 认证，所以正确配置浏览器之后，如果通过 keytab 获取 Kerberos ticket 之后，访问 FreeIPA 和 Koji 的 Web 界面时，会自动完成登录操作，而不需要使用密码。

### 平台部署过程中遇到的问题

#### Koji
1. koji regen-repo 出错

    * 错误日志：

        mergerepos.log

        ```
        Traceback (most recent call last):
          File "/usr/libexec/kojid/mergerepos", line 276, in <module>
              main(sys.argv[1:])
            File "/usr/libexec/kojid/mergerepos", line 271, in main
              merge.write_metadata()
            File "/usr/libexec/kojid/mergerepos", line 251, in write_metadata
              mdgen.doPkgMetadata()
            File "/usr/lib/python2.7/site-packages/createrepo/__init__.py", line 404, in doPkgMetadata
              if '://' in pkg: # remote
            File "/usr/lib/python2.7/site-packages/yum/packages.py", line 384, in __getitem__
              return getattr(self, key)
          TypeError: getattr(): attribute name must be string
        ```

    * 上游补丁：

        http://createrepo.baseurl.org/gitweb?p=createrepo.git;a=commitdiff;h=b8904f59773a478aedd416963ec451c678a6bb72

2. jenkins 时区问题

    除了覆盖 /etc/localtime 之外，仍然需要确保 /etc/sysconfig/clock 中 ZONE 的值，看起来后者优先。
