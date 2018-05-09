## Post-build

```sh
ssh router
cd /mnt && rm -f dist/arm-soft-mmc.tgz
cd /opt/etc
unlink profile && mv profile.opt profile

## check to make sure on opt
ssh router
env
```

```sh
lxc file pull ubu18/root/tomatoware/arm-soft-mmc.tgz .
scp arm-soft-mmc.tgz router:/mnt/dist/
```

## Updating buildroot + uclibc

These don't necessarily need to be updated together, but unless you use the pre-packaged versions in buildroot, you'll need to edit both each time you update one or the other.

* Download latest buildroot tar (if updating buildroot)
* Extract buildroot somewhere, or copy to `/tmp` if not updating
* For example, buildroot `2018.02.1`:

```
cd /tmp
tar xjf buildroot-2018.02.1.tar.bz2
cd buildroot-2018.02.1

wget 'https://downloads.uclibc-ng.org/releases/1.0.30/uClibc-ng-1.0.30.tar.xz'
sha256sum uClibc-ng-1.0.30.tar.xz
mv uClibc-ng-1.0.30.tar.xz ~/tomatoware/src/toolchain/dl/

# update this info with new sha256/version
nano package/uclibc/uclibc.hash

# update uclibc version at the top of this one
nano package/uclibc/uclibc.mk

# repackage
tar cjf buildroot-2018.02.1.tar.bz2 buildroot-2018.02.1
cp -f buildroot-2018.02.1.tar.bz2 ~/tomatoware/src/toolchain/buildroot-2018.02.1.tar.bz2
```