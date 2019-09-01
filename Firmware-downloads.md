The firmware archive for Roborock vacuums is available at [vacuumz.info](https://vacuumz.info/download/) maintained by  **swappers** from 4pda.ru conference.

## Modded firmware

Modified versions of firmware are located in root directories for corresponding generation of the device, i.e. [gen1](https://vacuumz.info/download/gen1/) for v1 and [gen2](https://vacuumz.info/download/gen2/) for S50/55.

Notable changes:
* On SSH connect shows general device information (IP, DID, current, token, FW version etc);
* Users _cleaner_ and _root_ have preset password _cleaner_;
* Pre-installed packages: wget, nano, htop, bbe, snmpd and Valetudo v0.2.3 (sorry);
* adbd replaced with full-featured one;
* Level of system logging is lowered;
* Firmware files with "2prc" in their names can make EU device to be recognized as PRC, "2eu" - vice-versa;
* Automatic firmware updates and checking for regional locks are disabled.

## Rooted firmware

Rooted versions of firmware are located in _stock_root/_ sub-directory for corresponding generation of the device, i.e. [gen1](https://vacuumz.info/download/gen1/stock_root/) for v1 and [gen2](https://vacuumz.info/download/gen2/stock_root/) for S50/55.

It contains no modifications except for pre-set password _cleaner_ to login via SSH and disabled firewall filtering for incoming connections to port 22.

## Stock firmware

Origin versions of firmware are located in _stock_root/_ sub-directory for corresponding generation of the device, i.e. [gen1](https://vacuumz.info/download/gen1/stock/) for v1 and [gen2](https://vacuumz.info/download/gen2/stock/) for S50/55.

## Firmware from Xiaomi CDN

If you don't trust the vacuums FW archive site but trust Xiaomi, you can download the firmware directly from its CDN.

Use the following URLs:
* https://cdn.awsde0.fds.api.mi-img.com/updpkg/ + &lt;**firmware filename**&gt; - for gen1;
* https://cdn.awsde0.fds.api.mi-img.com/rubys/updpkg/ + &lt;**firmware filename**&gt; - for gen2.

Firmware filenames can be checked in Stock firmware section at vacuums FW archive.