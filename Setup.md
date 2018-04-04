```sh
#!/bin/bash

_pref="opt"

if ! [[ -f /mnt/dists/arm-soft-$_pref.tgz ]]; then
	echo "distribution not found: \"arm-soft-$_pref.tgz\"";
	exit 1
fi

if ! [[ -d /$_pref ]]; then
	echo "mountpoint $_pref not present?";
	exit 1;
fi

cd /$_pref
rm -rf ./*
rm -f $_pref/.*

cd /mnt/dists
/bin/tar -xvf arm-soft-$_pref.tgz -C /$_pref

echo; echo;
echo '#cd /'"$_pref"'/scripts'
echo; echo;

exit 0;
```