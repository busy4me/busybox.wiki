[./busy4.me]: https://busy4.me
[busy4me]: https://busy4.me
[Virtual Assistant]: https://busy4.me
# INSTALL on Linux Debian 10
1. Install minimal Debian 10 Buster in  [VirtualBox](https://www.virtualbox.org/wiki/Downloads), just base, skip everything,  
ISO CD image from official website
[debian.org/debian-10.4.iso](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-10.4.0-amd64-netinst.iso) << 336MB direct link
2. Run bellow script in fresh terminal console  
 (all main software will be installed from official Debian repository)
 ``` shell
 wget busy4.me/initiv && bash ./initiv install
 ```
 3. After few minutes, You will see the Chrome browser and login window.
 4. Type your login and password and click OK. After successful, the login will be "walking around" the portal and simulate natural behavioral movements.
 5. Now, your _busy4me host_ is ready to operate via busy4.me website.
 ---

# INSTALL on Linux Debian 8 (Deprecated)
1. Install minimal Debian 8 Jessie in  [VirtualBox](https://www.virtualbox.org/wiki/Downloads), just base, skip everything,  
ISO CD image from official website
[debian.org/debian-8.11.iso](https://cdimage.debian.org/cdimage/archive/8.11.1/amd64/iso-cd/debian-8.11.1-amd64-netinst.iso) << 257MB direct link
2. Run bellow script in fresh terminal console  
 (all main software  will be installed from official Debian repository)


``` shell
wget busy4.me/init-0 && bash ./init-0
```
3. After few minutes, You will see the Chrome browser and login window.
4. Type your login and password and click OK. After successful, the login will be "walking around" the portal and simulate natural behavioral movements.
5. Now, your _busy4me host_ is ready to operate via busy4.me website.
---
⭐️ What is busy4.me?  
# busy4.me is:
* a special purpose Linux machine (eg. to do some automatic tasks) runs 24/7,
* safe, ie. all sensitive data are encrypted and stored locally,
* safe, behind firewall with default SSL and SSH authentication enabled for internet connection,
* open source under [Apache v.2](https://github.com/busy4me/busy/blob/master/LICENSE) license,
* controlled via Internet webpage, smartphone and tablet app,
* accessed behind firewall without open ports,
* Click&Play, designed to be easy to use and get started  
(ie. runs without complicated setup and installation for standard user),
* deeply configured for developers,  

⭐️ Where busy4.me can run?
# busy4.me can run:
* as Virtual Machine appliance (VMware, VirtualBox, etc.),
* as machine on dedicated hardware platform (PC i386, ARM, RaspberryPi, headless hardware eg. router)

⭐️
# Main goals
* clean and simple implementation in main Linux distributions eg. Ubuntu, Debian, CentOS, Rasbian
* minimalistic simple code,
* save storage and operating memory usage,
* independent,
* full support for automatic processes
* full support for high standard encrypted internet connection,

⭐️
# Genesis

Let's suppose you have some regular online tasks to do. For example, checking commercial process, running regular personal process in Social Media, checking if any specific event has occurred and react with specific action, etc.
In that case you have to login to your device and spend some time to do that tasks. Every day, every week, month and so on, and if you have a lot tasks to do, that will take a lot of your time.  
[./busy4me] will help to automate boring stuff and you will spend time for more attractive things from life.
Yes, it is some kind of robot, however in this case: more advanced, more integrated and safe to use.
The benefits are unbelievable.
You have time to go on green grass and machine will do everything for you.  
Be free and use your life!  
The machine with busy4me installed is named "Virtual Assistant" or "V-Assistant".

* This V-Assistant can be technically every electronic device with any operating system installed. At this time only Linux system is supported.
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
# ⚠️ Old syntax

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
busy DB -s
# show list of all tables
```
``` shell
busy DB --show table
# show all records in table, eg. busy DB --show fb_posts
```
``` shell
busy DB --create table
# create table, eg. busy DB -create fb_pages
```
``` shell
busy DB --drop table
# drop table
```
``` shell
busy DB --delete table
# delete table
```
available tables:
``` shell
socialmedia
fb_user
fb_posts
fb_groups
fb_group__metadata
fb_people
fb_friends
fb_user__UrlName
fb_pages
fb_page__metadata
fb_plan
yo_user
in_user
```
``` shell
busy DB --update fb_groups
# update fb_groups
# execute /opt/busy4me/fb/fb-groups
```
``` shell
busy DB --update fb_groups --category category
# update fb_groups
# execute /opt/busy4me/fb/fb-groups --category category
```
``` shell
busy DB --update fb_groups --collect-info
# collect info from first group from table fb_groups
# execute /opt/busy4me/fb/fb-collect-info
busy DB --update fb_groups --collect-info --loop
# collect info from all groups in fb_groups
# execute /opt/busy4me/fb/fb-collect-info --loop
```
``` shell
busy DB --update fb_groups --save-my-groups
# save user's groups in fb_groups table
# execute /opt/busy4me/fb/fb-save-my-groups
```
``` shell
busy DB --update fb_pages --save-my-pages
# save user's pages in fb_pages table
# execute /opt/busy4me/fb/fb-save-my-pages
```
``` shell
busy DB --update fb_friends --save-my-friends
# save user's friends in fb_friends table
# execute /opt/busy4me/fb/fb-save-my-friends
```

#### SYSTEM
- system commands
``` shell
busy SYSTEM --clip-clear
# set clipboard blank
# or
busy SYSTEM -cc
```
> more functions under development
---  
## update
- _"update"_ command run as _root_ 📌
``` shell
update --full
# update all files
```
``` shell
update --logrotate
# update /etc/logrotate.d/busy4me file
```
``` shell
update --cron_task
# update root cron tasks in /etc/cron.d/compare_logs_reboot
```
``` shell
update --binaries
# update big binary files only in "busy" directory
```
``` shell
update --tint2rc
# update tint2 config file
```
``` shell
update --openbox
# update openbox config file
```
``` shell
update -h|--help
# short help
```
``` ruby
update --update
# update itself, it is updating "update" file
```
``` ruby
update --busy
# update "busy" file
```
``` sh
update "[path/]file"
# update particular file, eg.
update "fb/fb-login"

# without path, update file from main directory busy4me, eg.
update "frame01"
# update file frame01
```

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
[busy4.me](http://busy4.me)  
Diagram 1 - classic user
```
   +--------+                    +--------------+                                
   |        |                    |              |                                
   |  user  |                    | Social media |                                
   |        |                    |              |                                
   +--------+                    +--------------+                                
        |                               |                                        
        | create demand                 |                                        
        |------------------------------>|                                        
        |                               |                                        
        |                 advertisement |                                        
        |<------------------------------|                                        
        |                               |                                        
        |                       control |                                        
        |<------------------------------|                                        
        |                               |                                        
+----------------+                      |                                        
| +------------+ |                      |                                        
| | iPhone App | |                      |                                        
| +------------+ |                      |                                        
|                |                      |                                        
| +-----------+  |              control |                                        
| |  Android  |  |<---------------------|                                        
| +-----------+  |                      |                                        
+----------------+                      |                                        
        |                               |                                        
        |                               |                                        
```

Diagram 2 - user supported by busy4.me
```
   +--------+                   +---------------+                +--------------+
   |        |                   |               |                |              |
   |  user  |                   |    busy4.me   |                | Social media |
   |        |                   |      host     |                |              |
   +--------+                   +---------------+                +--------------+
        |                               |                                |
        | create demand                 |                                |
        |------------------------------>|                                |
        |                               |                                |
        |            confirm and report |                                |
        |<------------------------------|                                |
        |                               |                                |
        |                               |                                |
+----------------+                      |                                |
| +------------+ |                      | Deployment Event               |
| | iPhone App | |                      |------------------------------->|
| +------------+ |                      |                                |
|                |                      |              Deployment Status |
| +-----------+  |               report |<-------------------------------|
| |  Android  |  |<---------------------|                                |
| +-----------+  |                      |                                |
|                |                      |                                |
| +-----------+  |                      |                 Implementation |
| |  busy4.me |  | control              |------------------------------->|
| |  webpage  |  |--------------------->|                                |
| +-----------+  |                      |                                |
+----------------+                      |                                |
        |                               |                                |
        | development                   |                                |
        |<--------------->              |                                |
        |                               |                                |
```
[busy4.me](http://busy4.me)
# Copyrights busy4.me
