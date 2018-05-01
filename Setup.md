## Installation prereqs

Assumes install stuff goes onto `/mnt`, which should have room to hold at least the `.tbz` and a few scripts.

**Folders**:

```sh
mkdir -p /mnt/dist
mkdir -p /mnt/setup
```

**setup/install-mmc.sh**:

```sh
#!/bin/bash

_pref="mmc"

if ! [[ -f /mnt/dist/arm-soft-$_pref.tgz ]]; then
	echo "distribution not found: \"arm-soft-$_pref.tgz\"";
	exit 1
fi

if ! [[ -d /$_pref ]]; then
	echo "mountpoint $_pref not present?";
	exit 1;
fi

if [[ -d /$_pref/home ]]; then
	echo "moving home folder from $_pref to /mnt";
	mv /$_pref/home /mnt/home
fi

echo "Removing all files/folders in $_pref";
cd /$_pref
rm -rf ./*
cd /
rm -f /$_pref/.*

echo "Extracting arm-soft-$_pref.tgz to /$_pref"
cd /mnt/dist
/bin/tar -xvf arm-soft-$_pref.tgz -C /$_pref

sleep 1;

if [[ -d /mnt/home ]]; then
	echo "Putting home folder back";
	mv /mnt/home /$_pref/home
	echo "Done"
fi

if [[ -f /mnt/profile ]]; then
	echo "Restoring profile";
	cp -f /mnt/profile /$_pref/etc/profile
fi

#cp -f /mnt/profile profile

#cd /opt/etc
#mv profile profile.opt
#ln -s /mmc/etc/profile profile

echo; echo;
echo 'All done!';
echo; echo;


exit 0;
```