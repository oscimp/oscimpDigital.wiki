# buildroot

[buildroot](http://www.buildroot.org) has two goals:
- building a full operating system for a target with a different architecture (ARM in the context of *oscimpDigital*);
- building a toolchain to allows user to
  [cross-compile](https://en.wikipedia.org/wiki/Cross_compiler) applications for the
  targeted hardware

In a focus of *oscimpDigital* ecosystem, targets are based on ARM processor
(*Zynq* or *SocFPGA*), so, this tool is mandatory to have the operating system, building
driver and library, and project user applications.

## How-to use it

Depending on the target board an additional repository must be cloned. This
repository act as a plugin for buildroot, to mainly providing boards default
configuration, known to work with *oscimpDigital*. This type of plugin is called
[BR2_EXTERNAL](https://buildroot.org/downloads/manual/manual.html#outside-br-custom)

### Prerequisites

*buildroot* has requirement (tools and libraries). These ones must be installed in development station.
To avoid dupplicate documentation and an out-of-date list, see
[requirement](https://buildroot.org/downloads/manual/manual.html#requirement)

### Download buildroot archive
You need to download the buildroot tarball:
```bash
wget https://buildroot.org/downloads/buildroot-YYYY.MM.R.tar.gz
```

Currently YYYY.MM.R is 2019.05.1.

### Clone extension repository

For redpitaya 14 & 16:
```bash
$ git clone https://github.com/trabucayre/redpitaya
```

For zedboard, zc706, de0nanoSoc:
```bash
$ git clone https://github.com/trabucayre/buildroot_external
```

### Configure environment

To add the support you need to source **sourceme.ggm** file to add **BR2_EXTERNAL** to
your env (it's possible to add <code>export
BR2_EXTERNAL=/somewhere/theRepo</code> in *.bashrc*).

Now, in buildroot directory:

You can use for 14-bit Redpitaya
```bash
make redpitaya_defconfig
```
for 16-bit Redpitaya
```bash
make redpitaya16_defconfig
```
for zedboard
```bash
make zedboard_defconfig
```
for zc706
```bash
make zc706_defconfig
```
for de0nanoSoc
```bash
make de0nanosoc_defconfig
```
to configure buildroot

### Change default configuration / add additional packages

All libraries, tools and applications in *buildroot* are called package.

It's possible to modify default configuration to select packages to add in the *firmware* of the board.
This is done by using command:
```bash
make menuconfig
```
- **up** and **down** are used to select option and move in menu;
- **enter** is used to open a submenu;
- **space** to enable/disable a package
- **esc** to go out from a submenu or go back in the terminal.

### build all
Now, with default, or modified, configuration, next step is to build everything
(cross-compiler, u-boot, linux and filesystem):
```bash
make
```

### flash the SD card
After build finished an **sdcard.img** is generated in *output/images*
directory.

It's time to flash your SD card with this disk image by using:
```bash
sudo dd if=output/images/sdcard.img of=/dev/yourSdCard bs=4M
```
where **/dev/yourSdCard** is usually **/dev/sdb** or **/dev/mmcblk0**

<span style="color:red">**NOTE:
This step will destroy all current content of /dev/xxx. So, big care must be
taken about this. dmesg will help you to verify the name of your SD
card**</span>

Tweaks
------

### IP address
By default, all boards are configured with IP address 192.168.0.10, to change this value
*/etc/network/interfaces* must be updated. This file is located in the second
partition of the SD card;

default configuration is:
```
auto eth0
iface eth0 inet static
    address 192.168.0.10
    netmask 255.255.255.0
    network 192.168.0.0
    broadcast 192.168.0.255
    gateway 192.168.0.2

```

For example, if you want to use 192.168.10.x network:
```
auto eth0
iface eth0 inet static
    address 192.168.10.10
    netmask 255.255.255.0
    network 192.168.10.0
    broadcast 192.168.10.255
    gateway 192.168.10.2
```

### MAC address (*Redpitaya only*)

ethernet MAC address is generates ramdomly (in fact it's always the same). If
you have more than one *redpitaya* and you want to use an DHCP server to set the IP,
the next line
```
ethaddr=xx:xx:xx:xx
```
has to be added in the **uEnv.txt** file, located in the first SD-card partition.

**Note: a sticker with the Official MAC address is glued in the *redpitaya*
ethernet connector.**

## Refs
- [buildroot manual](https://buildroot.org/downloads/manual/manual.html)
- [buildroot quick start](https://buildroot.org/downloads/manual/manual.html#_buildroot_quick_start)
