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

############ SETTINGS ############
_pref="mmc"
backup_prefix="/mnt"

##################################
prefix="/$_pref"

if ! [[ -f $backup_prefix/dist/arm-soft-$_pref.tgz ]]; then
	echo "distribution not found: \"arm-soft-$_pref.tgz\"";
	exit 1
fi

if ! [[ -d $prefix ]]; then
	echo "mountpoint $_pref not present?";
	exit 1;
fi

if [[ -d $prefix/home ]]; then
	echo "moving home folder from $_pref to $backup_prefix";
	[[ -d $backup_prefix/home ]] && echo "$backup_prefix/home exists, remove or rename it" && exit 1;
	mv $prefix/home $backup_prefix/home
fi

echo "Removing all files/folders in $_pref";
cd $prefix
rm -rf ./*
cd /
rm -f $prefix/.*

echo "Extracting arm-soft-$_pref.tgz to $prefix"
cd $backup_prefix/dist
/bin/tar -xf arm-soft-$_pref.tgz -C $prefix

sleep 1;

if [[ -d $backup_prefix/home ]]; then
	echo "Putting home folder back";
	mv $backup_prefix/home $prefix/home
	echo "Done"
fi

if [[ -f $backup_prefix/profile ]]; then
	echo "Restoring profile";
	cp -f $backup_prefix/profile $prefix/etc/profile
fi

#cp -f $backup_prefix/profile profile

#cd /opt/etc
#mv profile profile.opt
#ln -s $prefix/etc/profile profile

echo; echo;
echo 'All done!';
echo; echo;


exit 0;
```