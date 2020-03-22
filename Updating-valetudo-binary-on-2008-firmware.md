This note applies for those who has already installed any 2008+ firmware image, which was created with [vacuumz image builder](https://github.com/zvldz/vacuum) by **zvldz**.

This procedure is a bit different compared to upgrades on all previous firmware versions since roborock changed OS to very stripped down version and many tools like `dpkg` are now missing.

Anyway, to correctly replace valetudo RE binary with a new version, login to SSH console of your vacuum using login `root` and password `cleaner` (or whatever password if you changed it) and perform the next sequence of commands:

```
/etc/init/S11valetudo stop
cd /mnt/data/valetudo
wget -O - <packed valetudo binary URL> | tar zxf -
mv valetudo /usr/local/bin
/etc/init/S11valetudo start
```

Replace `<packed valetudo binary URL>` to complete link of current valetudo release found on Releases section of this site. At the time of writing it was https://github.com/rand256/valetudo/releases/download/0.9.0-beta2/valetudo.tar.gz.

This way you'll immediately get updated valetudo RE version on your device. No reboots required.