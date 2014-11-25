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
