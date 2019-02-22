## Installation prereqs

Assumes install stuff goes onto `/mnt`, which should have room to hold at least the `.tbz` and a few scripts.

**Folders**:

```sh
mkdir -p /mnt/dist
mkdir -p /mnt/setup
mkdir -p /mmc/home
nano /mnt/setup/install-mmc.sh

# copy/paste script from below

chmod +x /mnt/setup/install-mmc.sh
cd /mnt/setup
./install-mmc.sh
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

if [[ -d $prefix/bin/go ]]; then
	echo "moving bin/go from $_pref to $backup_prefix";
	[[ -d $backup_prefix/$prefix-go ]] && echo "$backup_prefix/$prefix-go exists, remove or rename it" && exit 1;
	mv $prefix/bin/go $backup_prefix/$prefix-go
fi

if [[ -d $prefix/go ]]; then
	echo "moving go workdir from $_pref to $backup_prefix";
	mv $prefix/go $backup_prefix/$prefix-gowork
fi

echo "Removing all files/folders in $_pref";
cd /
rm -rf $prefix/*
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

if [[ -d $backup_prefix/$prefix-go ]]; then
	echo "Restoring go install";
	mv $backup_prefix/$prefix-go $prefix/bin/go
fi

if [[ -d $backup_prefix/$prefix-gowork ]]; then
	echo "Restoring go work directory";
	mv $backup_prefix/$prefix-gowork $prefix/go
fi

#cp -f $backup_prefix/profile profile

cd /opt/etc
mv profile profile.opt
! [[ $? -eq 0 ]] && echo "profile DNE?" && exit 1;
if ! [[ -f profile ]]; then
	ln -s /mmc/etc/profile profile
else
	echo "/opt/etc/profile could not be moved";
	exit 1;
fi
#cd /opt/etc
#mv profile profile.opt
#ln -s $prefix/etc/profile profile

echo; echo;
echo 'All done!';
echo; echo;


exit 0;
```