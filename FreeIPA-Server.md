### FreeIPA Server

* **IP Adress** ：        192.168.3.200

* **REALM** :        ZHAOCHAO.EAYUNOS.EAYUN.COM

* **Available User** ：    eayunos（密码：1qaz2wsx）

### How to use FreeIPA Server

1. add DNS nameserver

    As FreeIPA is based on DNS, so you have to add 192.168.3.200 to your DNS server list.

2. FreeIPA user management

    The available user - eayunos - has permission to create user, so if you want to test on FreeIPA users, you can use eayunos to create other users.

3. Integrate EayunOS with FreeIPA service

    Use the CLI command - engine-manage-domains - to do the job.
