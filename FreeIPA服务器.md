### FreeIPA服务器基本情况
** 地址 ** ：        192.168.3.200

** REALM ** :        ZHAOCHAO.EAYUNOS.EAYUN.COM

** 可用用户 ** ：    eanyunos（密码：1qaz2wsx）

### 使用FreeIPA服务器

#### 1. 添加服务器IP地址为DNS服务器
由于FreeIPA和DNS联系紧密，目前192.168.3.200上也配置了DNS服务。

为了访问FreeIPA的web管理界面，需要首先将192.168.3.200添加到自己的DNS服务器列表中。

#### 2. 管理用户
eayunos用户具有管理用户的权限，使用该用户登录FreeIPA的web管理界面进行操作。

#### 3. 在EayunOS Manager中使用FreeIPA服务
使用engine-manage-domains添加。
