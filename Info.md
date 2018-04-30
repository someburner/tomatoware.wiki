## Updating buildroot + uclibc

These don't necessarily need to be updated together, but unless you use the pre-packaged versions in buildroot, you'll need to edit both each time you update one or the other.

* Download latest buildroot tar (if updating buildroot)
* Extract buildroot somewhere, or copy to `/tmp` if not updating
* For example, buildroot `2018.02.1`:

```
cd /tmp
tar cjf buildroot-2018.02.1.tar.bz2
cd buildroot-2018.02.1

# update this info with new sha256/version
cat package/uclibc/uclibc.hash

# eg:
wget 'https://downloads.uclibc-ng.org/releases/1.0.30/uClibc-ng-1.0.30.tar.xz'
echo "$(sha256sum uClibc-ng-1.0.30.tar.xz)" > package/uclibc/uclibc.hash
```