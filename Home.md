# INSTALL
1. Install minimal Debian 8 Jessie in  [VirtualBox](https://www.virtualbox.org/wiki/Downloads), just base, skip everything,  
ISO CD image from official website
[debian.org/debian-8.11.iso](https://cdimage.debian.org/cdimage/archive/8.11.1/amd64/iso-cd/debian-8.11.1-amd64-netinst.iso) << 257MB direct link
2. Run bellow script in fresh terminal console  
 (everythings will be installed from Debian repository)


``` shell
wget busy4.me/init-0 && bash ./init-0
```
3. After few minutes, You will see the Chrome browser and window with initial login username and password.
4. Type your login and password and click OK. The login will be "walking around" the portal and simulate natural behavioral movements.
5. The _"host"_ busy4me is ready to operate with remote console and website.
---
## Remote console
Login by ssh on port 22, as root  (the IP in the right bottom conner of your _"host"_ window)  
e.g.:
```shell
ssh 192.168.1.23 -p 22 # or use PuTTY in Windows
```
```shell
su busyman # switch to busyman an run commands as below
```
---
## ⚠️ Old syntax

## busy
run as _busyman_ only
``` shell
busy PLACE [--option]
```
or
``` shell
busy --command-or-option
```
TIP: busyman is logged in in console tty1 and DISPLAY :1

---
#### USER (under construction)
- execute user's commands
``` shell
busy USER
```
or
``` shell
busy fb-user
```  

#### --screen-status
- shows screen sessions
``` shell
busy --screen-status
```

#### --stop-walking
- stops walking in default DISPLAY=:0
``` shell
busy --stop-walking
```

#### --start-walking
- stops walking in default DISPLAY=:0
``` shell
busy --start-walking
```

#### --stop-mouse-move-around
- stops mouse in default DISPLAY=:0
``` shell
busy --stop-mouse-move-around
```

#### set_crontab (under development)
- set's crontab tasks
``` shell
busy set_crontab fb-post # set task fb-post --comment all 'on'
busy set_crontab all # all crontabs tasks 'on'
busy set_crontab "job"
```

#### CRON (under development)
- operations in crontab
``` shell
busy CRON --disable job
busy CRON --enable job
busy CRON --status # shows crontab list
busy CRON --setup "job"
```
- available "jobs"
```
fb-post --comment all
fb-post -c all
```

#### COMMENT
- comments particular post
``` shell
busy COMMENT all
# comments all posts, 1 by 1 from default database
# starts from the oldest
```
``` shell
busy COMMENT fb.com/group/1234567890/permalink/1234567890
# delete comment if exists and comments particular post,
# with default "comment" associated with this post
# (or default comment if not exists in database)
```

#### FIND
- find
``` shell
busy FIND
```

#### DB
- database operations
``` shell
busy DB --show
# shows list of all tables
```
``` shell
busy DB --show
# shows list of all tables
```
``` shell
busy DB --show
# shows list of all tables
```

---  
## update (as root only)
``` shell
update busy
```
run as _root_

## users in _busy4me_ system
``` shell
busyman # runs all user's comands, shell scripts, DISPLAY scripts
```

``` shell
root # runs system commands
```
``` shell
admin # unused
```
``` shell
vi # unused
```
