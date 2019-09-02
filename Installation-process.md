## Overview

1. Provisioning the vacuum and getting its token;
1. Downloading pre-rooted firmware;
1. Flashing pre-rooted firmware;
1. Installing Valetudo.

## Getting the token

The simplest way to get the token is to install a modified version of _Mi Home_ app by _vevs_. You can get it i.e. [here](https://apkvision.com/app/modified-mi-home-by-vevs-38331/) or otherwise google the Internet. It can not only setup the device to connect to your Wi-Fi network, but also can show current device _token_ which will be required for flashing firmware.

If you happen not to have an Android device, you may want to try using _BlueStacks_ Android emulator and installing _Mi Home_ mod there.

So, provision your vacuum normally as you do with genuine _Mi Home_ app, next find the token of the device. After you've successfully got the token, you may want to uninstall this app since you won't need it anymore.

## Downloading pre-rooted firmware

There are several locations where you can download a pre-rooted firmware.

Some links are provided on the [firmware downloads](https://github.com/rand256/valetudo/wiki/Firmware-downloads) page. You may choose between modded firmware or just pre-rooted ones: they both have pre-set password _cleaner_ for connecting to the device via SSH.

Some may want to use [dustBuilder](https://dustbuilder.xvm.mit.edu/) service to get a firmware with injected crypto key for passwordless SSH connection. And for sure it is possible to build your own firmware image yourself using [dustcloud imagebuilder](https://github.com/dgiese/dustcloud/tree/master/devices/xiaomi.vacuum/firmwarebuilder) script, though you'll need a linux-based VM in this case.

## Flashing firmware from Windows PC

To flash the firmware under Windows there's a tool called [WIN-MIROBO](https://fs.erinome.net/tools/win-mirobo-1.1.0-min.zip). To use it, unzip to any folder and edit file called win-mirobo.ini. You need to specify the IP-address of the vacuum (that it got from Wi-Fi router) and its _token_.

Next you need to put firmware image file to _firmwares_ folder. Then just run win-mirobo.bat (it doesn't require admin permissions). It will run a console application, all the menu options are self-explanatory.

To successfully begin firmware installation you may need to temporary disable any firewall software on the computer. This is required since it is the vacuum which connects to the PC to get the image file, not vise versa, thus requirements to allow incoming connections.

Also you can flash custom sound packs using this tool.

## Flashing firmware from a Mobile device

It is also possible to flash firmware using [XVacuum Firmware](https://forum.xda-developers.com/android/apps-games/app-xvacuum-firmware-xiaomi-vacuum-t3896526) app from your smartphone. This app is obviously not available from the official stores, it can be installed manually from the xda-developers.com site. Root access is not required for using it.

## Installing valetudo

As long as you have rooted firmware on the vacuum, now you just need to place some files into the right places on the device. You will need any SCP-based (or SFTP) file manager for that (or be an experienced SSH console user). Freeware WinSCP will do for Windows PC, something like ES File Explorer will be fine for an Android device.

If you're OK with using pre-built binary, start with downloading latest valetudo release. If not, just proceed to [deployment](https://github.com/rand256/valetudo/tree/testing/deployment) section and follow the README there.

Next if you are to use GUI file manager, you'll need to unpack _.tar.gz_ archive since current releases are compressed. Then upload _valetudo_ binary to _/usr/local/bin_ path on the vacuum and make sure it has the executable permissions (744) set. 

Or, if you're comfortable with SSH console, you can upload packed binary to the vacuum and unpack it on the device itself by using _tar zxf _filename__ command, followed by moving the unpacked file into the aforementioned location.

Next copy [valetudo.conf](https://github.com/rand256/valetudo/blob/testing/deployment/valetudo.conf) file to upstart scripts directory at _/etc/init_, this will make valetudo app start on the device's boot.

Then you need to _insert_ into existing files the next two files contents:

* [hosts](https://github.com/rand256/valetudo/blob/testing/deployment/etc/hosts) append to the end of _/etc/hosts_ file;
* [rc.local](https://github.com/rand256/valetudo/blob/testing/deployment/etc/rc.local) insert just before _exit 0_ line in the _/etc/rc.local_ file.

When finished, just reboot the device either by long pressing "ON" physical button on the device itself until it shuts down and then quick clicking it again for device to boot, or by issuing _reboot_ command into SSH console.

After device reboots, you should be able to see Valetudo webGUI at http://your.vacuum.ip.address/ in your favorite browser.