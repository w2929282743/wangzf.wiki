## 用户账号文件结构：
### /etc/passwd文件的格式大致如下，以冒号分割：
* root: x :0:0:root:/root:/bin/bash
* bin: x :1:1:bin:/bin:/sbin/nologin
* daemon: x :2:2:daemon:/sbin:/sbin/nologin
* 总该七项依次是：账号：密码（为了安全,实际在/etc/shadow）：UID：GID：用户信息说明：主文件夹：Shell。
### /etc/shadow的文件格式及含义，以冒号分割：
* root:$6$DRbCVHmW$YWyk3dgHufMA76fjO9KHDzVLgw8ZAq72PU0W1aHGyqGiejPWMQK2umXZ0ONHAYRe9EUPxYZ2mT62uxFnN4.qR/:17757:0:99999:7:::
* bin:*:17110:0:99999:7:::
* daemon:*:17110:0:99999:7:::
* 共有九项依次是：账号名称：密码（加密的）：最近更改日期：密码不可改动的天数：密码需要改动的天数：密码需要更改期限前的提示参数：密码过期后的宽限时间：账号失效日期：（保留项）

### 有效与初始化用户组：groups，newgrp
* 与用户对应还有用户组的概念，需要了解一下/etc/group 与 /etc/shadow文件：
* root: x :0:
* bin: x :1:
* daemon: x :2:
* mysql: x :994:
* maimai: x :1001:
* taou: x :1002:
* 如上图文件内样子，共有四项：用户组名：用户组密码（用x表示在/etc/shadow中）：GID：此用户支持的名称

* 其中像UID,GID的权限介绍：0表示系统管理员，1~499的权限与特性并没有不一样，500位保留账号，大于500的UID、GID给一般用户。

### 常用的Linux账号管理相关命令的使用：
* groups：查看当前登录用户所属的用户组。
* newgrp：切换用户组，前提是，你所切换的用户组必须是你已经支持的用户组。切换完成之后，使用 touch file1命令，就可以将该文件的所属用户组同步成切换之后的情况。
* useradd：（见鸟哥linux基础篇详细看参数信息 p409）默认创建的用户权限为700，例如useradd wangzf ;会对应创建一个同名用户、用户组，在/home目录下创建一个/wangzf的目录，然后你可以为该账号设置密码passwd wangzf，然后就可以使用该用户的账号和密码来登录这个主机了，而且对除了/home/wangzf/意外没有任何操作权限，只有读的权限。（一般保护主机，有方便其他人查看就可以使用这个方法）
* usermod 为用户设置参数想要改变的时候可以使用或者直接进行修改对应的配置文件即可。
* userdel：使用很简单，userdel -r wangzf 就可以啦。基本就是清除/etc/passwd , /etc/shadow, /etc/group , /etc/gshadow , /home/wangzf , /var/spool/mail/username.中对应文件中的数据。
* 对应还有新增与删除用户组：groupadd,groupdel,gpasswd等等




