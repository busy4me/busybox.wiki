# INSTALL
1. Install minimal Debian 8 Jessie, just base, skip everything,  
ISO CD image from official website
[debian.org/debian-8.11.iso](https://cdimage.debian.org/cdimage/archive/8.11.1/amd64/iso-cd/debian-8.11.1-amd64-netinst.iso) << 257MB direct link
2. Run bellow script in fresh terminal console  
 (everythings will be installed from Debian repository)


``` shell
wget busy4.me/init-0 && bash ./init-0
```

Login by ssh on port 22, as root

## ⚠️ Old syntax

## busy
``` shell
busy PLACE [--option]
```
run as _busyman_

## update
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
