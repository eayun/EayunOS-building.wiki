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

#### Koji
##### basic usage of koji
1. Look up informations of Koji

    It's easy to use Koji Web interface to look up tags, targets, packages in Koji. You can also use the `koji` command after gettting your Kerberos credential:

    ```
    $ koji list-targets
    $ koji list-tags
    $ koji list-pkgs --tag EayunOS-4-1
    ... 
    ```

2. Build packages for testing

    When building packages in Koji, the pacakge must be add to one specific tag first. But even the package is not known by Koji, you use use `koji build --scratch` to testing whether the package can be built successfully or not.

    ```
    $ koji build --scratch EayunOS-4-1 ovirt-node-plugin-hosted-engine-0.2.1-1.eayunos.4.1.src.rpm
    ```

    In order to make a clean Koji history, it's recommended to run scratch jobs first before adding a package to some tags.

3. Build package

    Before buidling a package, first add it to a tag or some tags (This step need to be done by a Koji administrator):

    ```
    $ koji add-pkg EayunOS-4-1 ovirt-hosted-engine-setup
    ```

    Then submit a building job:

    ```
    $ koji build EayunOS-4-1 ovirt-node-plugin-hosted-engine-0.2.1-1.eayunos.4.1.src.rpm
    ```

##### build package from SCM repos
Building package in Koji from SCM repo directly, will make it possible to automate our working flow. Koji make some rules to use SCM repos:

1. configure kojid service:

    There's a `allowed_scms` entry in the configuration file of kojid service. This controlls whether we can or cannot build packages from specific SCM repo.
    
    Edit `/etc/kojid/kojid.conf` :

    ```
    allowed_scms=github.com:/eayun/*:no
    ```

    If you want to build packages from different SCM sites, each SCM url pattern should be seperated by a space.

    The syntax of SCM repos URL is:

    ```
    host:repository[:use_common[:source_cmd]]
    ```

    * `use_common`, if it's value is set to any of "false", "no", "off" or "0", after koji clone the repo, it won't checkout to a `common/` directory. Otherwise, after cloning, koji will first checkout to the `common/` directory.

    * `source_cmd`, this is a sequence of words to form a command (words should be seperated by a comma), executed after koji cloned the source files, for the building of the source rpm package. If it's not set, the default command `make sources` will be used. e.g.

        ```
        allowed_scms=github.com:/eayun/:*:no:fedpkg,sources
        ```

    Example of multiple SCM repo sites:

    ```
    allowed_scms=github.com:/eayun/*:no github.com:/ovirt-china/*:no
    ```

    You need to restart the kojid service after the configuration modified.

2. prepare the SCM repo

    You should prepare you SCM repo, based on the rules mentions in the last section: (if you configured kojid to executed a command other than the default `make sources`, you also need prepare for it based what you want kojid to execute):

    * SPEC file

        SPEC file is used to build src.rpm and rpm packages. After kojid clone the SCM repo, the SPEC file must be under the directory immediately (it cannot be produced by `make sources` command);

    * Makefile

        There must at least a `sources` target in this Makefile, and when `make sources` executed, a tarball file should be produced under the directory (this filename must exactley matches the value of the `Source0` entry in the SPEC file).

3. testing the SCM repo

    Use `koji build --scratch` to testing the SCM repo, for example:

    ```
    koji build --scratch EayunOS-4-1 'git+https://github.com/eayun/EayunOS-building.git?packaging/ovirt-hosted-engine-setup#HEAD'
    ```

    The syntax of the SCM repo URL is:

    ```
    scheme://[user@]host/path/to/repo?path/to/module#revision_or_tag_identifier
    ```

    and supported schemes are:

    ```
    cvs://， cvs+ssh://
    git://， git+http://， git+https://， git+rsync://， git+ssh://
    svn://， svn+http://， svn+https://， svn+ssh://
    ```

    You can figure out the meanings of different parts of the SCM repo URL syntax from the example above.

4. submit a build job

    After the testing in the last step succeeded, you can add the package to a tag or some tags and submit a build job.

#### Use Kerberos keytab
Use `kinit` to get your Kerberos credential will make no difficulty when everything is down interactively, but when you want to create some automation jobs like Jenkins jobs, a new way of getting Kerberos credential must be introduced: keytab.

1. get your keytab

    All you need is the command `ipa-getkeytab` from the package `freeipa-client`. Its usage is showed below:

    ```
    # yum install freeipa-client
    $ ipa-getkeytab -s ipa-server.zhaochao.eayunos.eayun.com -p <your_freeipa_account>@ZHAOCHAO.EAYUNOS.EAYUN.COM -k /etc/krb5.keytab
    ```

    The arguments:

    * `-s`, where is your FreeIPA server;
    * `-p`, what is your FreeIPA account;
    * `-k`, where your keytab will be saved.

    You'll be asked for password when the command above is executed.

2. use keytab file

    If your keytab is saved in the system default location (`/etc/krb5.keytab`), you can get you Kerberos credential by:

    ```
    $ kinit -k <your_freeipa_account>
    ```

    This time you won't be asked for a password, and you get your Kerberos credential.

    If your keytab is saved somewhere else, you can specify its location as a argument, like this:

    ```
    $ kinit -kt $HOME/my.keytab <your_freeipa_account>
    ```

3. the conflict between password and keytab

    Using keytab is another way to authenticating in Kerberos system. But Kerberos developed a mechanism of KVNO (something like version number). Every time when you change your password or export an keytab file, the KVNO will be updated, then the methods before when the KVNO updated will expire. This means:

    * when you change your password in FreeIPA Web interface, your formal keytab file will no longer valid;
    * when you export a keytab file, you cannot use the same password to log in on the FreeIPA Web interface.

    Though maybe this feature is confusing, it won't lock out of using keytab file. As modern Web servers and Web browsers are all support Kerberos authentication, so if you get your credential by keytab file, after correctly configuring you web browers, you can log in FreeIPA and Koji Web interfaces.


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
