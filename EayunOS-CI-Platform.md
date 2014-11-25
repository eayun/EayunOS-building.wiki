### Introduction
EayunOS CI platform is built by 3 main parts: FreeIPA, Koji, Jenkins. We build this platform trying to standardize our workflow of EayunOS.

These three parts are almost working by now, but their configurations may be changed from time to time based on our pratices. And this wiki page will try to follow the latest status of the platform.

### How to Use

#### Accessing the services
1. FreeIPA

    Use FreeIPA Web interface, and we mainly need this to create our own accounts. After accounts are created, we seldom come back here.

    FreeIPA Web URL:

    https://ipa-server.zhaochao.eayunos.eayun.com

2. Koji

    Koji has two interfaces: Web UI and CLI command.

    * Web UI

        https://koji.zhaochao.eayunos.eayun.com/koji

        the Web UI is used to view tasks, tags, targets, packages, etc. We almost can't do any building releated operations in the Web UI.

    * CLI command

        CLI command is koji, everything Koji can do is issued by this command.

3. Jenkins

    Jenkins Web URL:

    https://192.168.3.239:9080

#### Account
1. In EayunOS CI platform, all authentication relate jobs are through FreeIPA service;
2. By now, in ipa-server.zhaochao.eayunos.eayun.com, the user eayunos has permission to create user. So everybody need create his/her own account. Informations about FreeIPA server, there is another wiki page:

    [[FreeIPA Server]]

3. After your FreeIPA account is created, please login on https://ipa-server.zhaochao.eayunos.eayun.com for the first time, and you will be asked to change your password;
4. FreeIPA Service uses the default password policy, e.g. the minimal lenght is 8, max lifetime is 90 days, etc. Please take care about your account status.
5. After FreeIPA account is created, it can be used to work with Koji and Jenkins immediately:

    * Koji:

        1. Install koji and kerberos client:

            ```
            # yum install koji krb5-workstation
            ```

        2. Modify /etc/krb5.conf

            Example of CentOS 7:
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

        3. Modify /etc/koji.conf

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

        4. Get Kerberos initial credential:

            ```
            $ kinit xxx (use your FreeIPA account）
            Password for xxx@ZHAOCHAO.EAYUNOS.EAYUN.COM:  （enter your FreeIPA password）

            After that, you can use the command - klist - to check your credential:
            $ klist
            ```

        5. Test whether koji client can login

            ```
            $ koji moshimoshi
            ```

    * Jenkins

        Use your FreeIPA account and password to login on Jenkins Web interface.

### Known Issues during the deployment of EayunOS CI platform:

#### Koji
1. koji regen-repo failed

    * Error messages:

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

    * patch from upstream:

        http://createrepo.baseurl.org/gitweb?p=createrepo.git;a=commitdiff;h=b8904f59773a478aedd416963ec451c678a6bb72

2. jenkins timezone

    The variable "ZONE" in /etc/sysconfig/clock should be correct, its value will override /etc/localtime.
