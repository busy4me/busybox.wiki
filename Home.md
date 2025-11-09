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
* open source under [Apache v.2](https://github.com/busy4me/busybox/blob/master/LICENSE) license,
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
su busybox # switch to busybox user and run commands as below
```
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

## users in _busybox_ system
``` shell
busybox # runs all user's commands, shell scripts, DISPLAY scripts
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
Diagram 1 - Classic User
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
