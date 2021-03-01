# buildroot

[buildroot](http://www.buildroot.org) has two goals:
- building a full operating system for a target with a different architecture (ARM in the context of *oscimpDigital*);
- building a toolchain to allow users to
  [cross-compile](https://en.wikipedia.org/wiki/Cross_compiler) applications for the
  targeted hardware

In the context of *oscimpDigital* ecosystem, targets are based on ARM processors
(*Zynq* or *SocFPGA*) while the host computer on which the user is working is most commonly running an AMD64 compatible processor: Buildroot is needed to cross-compile the operating system, for building the OscimpDigital
drivers and libraries, and user applications. It will be assumed that the host computer is running a flavour of the Linux-based operating system.

Full Buildroot compilation will take anything from half an hour to several hours depending on internet connection and computer speed, and will require about 8 GB of disk space for a basic setup.

## Structure

Buildroot structure with an additional BR2_EXTERNAL repository used to extends package list and/or boards configuration.

![brStruct](http://kmf2.trabucayre.com/br_struct.png)

Buildroot structure is always the same with:
- **configs**: directory where defaults boards configuration are stored
- **package**: this directory contains many subdirectories with recipes to build libraries or applications
- **dl**: location where downloaded archives are stored
- **board**: contain a subtree with files, patches and documentation about boards
- **output**: this subtree is populate by buildroot with some important directories:
  - **host**: everything mandatory to cross-compile (cross-compiler, libraries, tools used in build-time)  - **target**: directory where final binaries are installed, used to generate disk image
  - **images**: final resulting files, with the most important (in red): sdcard.img. This file will be used to flash the SD-card
  - **build**: buildroot working directory for cross-compile step

The right part of the figure show an extension, with a similar structure. See below for more details.

## How-to use it

Buildroot supports a basic set of boards which does not include the Red Pitaya. To add
support for a target board that is not officially supported, an additional repository must be cloned. This
repository acts as a plugin for buildroot, providing a default
configuration, known to work with *oscimpDigital*. This type of plugin is called
[BR2_EXTERNAL](https://buildroot.org/downloads/manual/manual.html#outside-br-custom)

### Prerequisites

*buildroot* has requirement (tools and libraries). They must be installed on the host development computer.
To avoid duplicate documentation and an out-of-date list, see
[requirement](https://buildroot.org/downloads/manual/manual.html#requirement) in the Buildroot documentation.

### Download buildroot archive
Get the lastest version of buildroot compatible:
```bash
wget https://buildroot.org/downloads/buildroot-YYYY.MM.R.tar.gz
tar -xf buildroot-YYYY.MM.R.tar.gz
```

Currently (March 1, 2021) YYYY.MM.R is 2020.11.1.

### Prepare board support for buildroot

Clone extension repository, depending on the targeted board.

For redpitaya 14 & 16 bits:
```bash
git clone https://github.com/trabucayre/redpitaya.git
```

For zedboard, zc706, de0nanoSoc:
```bash
git clone https://github.com/trabucayre/buildroot-external.git
```
For the Redpitayas, check the network configuration in the `redpitaya/boards/redpitaya/overlay/etc/network/interfaces` file.
[Trabucayre's readme](https://github.com/trabucayre/redpitaya/blob/master/README.md#ip-address) contains examples for static interface configurations.

### Environment configuration

To add support for the new board through the **BR2_EXTERNAL** mechanism, 
the `sourceme.ggm` configuration file must be loaded (``source``) to define variables:
```bash
source redpitaya/sourceme.ggm
```
This procedure can be automated by adding <code>export
BR2_EXTERNAL=/somewhere/theRepo</code> in `.bashrc`).

Now, in the Buildroot directory reached with

```bash
cd buildroot-YYYY.MM.R
```
configure buildroot using:

for 14-bit Redpitaya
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

### Change default configuration / add additional packages

All libraries, tools and applications in *buildroot* are called packages.

The default configuration can be modified by adding packages which will be found in the *firmware* of the board.
This is achieved by using the command:
```bash
make menuconfig
```
- **up** and **down** are used to select option and move in menus;
- **enter** is used to open a submenu;
- **space** to enable/disable a package
- **esc** to go out from a submenu or go back in the terminal.

For example, for using Python and the associated web server Remi, the following packages
are added:

python3: `Target packages -> Interpreter languages and scripting  ->[*] python3`

python3-lxml: `Target packages -> Interpreter languages and scripting  -> External python modules  -> [*] python-lxml`

python-pyzmq: `Target packages -> Interpreter languages and scripting  -> External python modules  -> [*] python-pyzmq`

python-remi: `Target packages -> Interpreter languages and scripting  -> External python modules  -> [*] python-remi`

### build all

Now, with default, or modified, configuration, the next step is to build everything
(cross-compiler, bootloader u-boot, operating system kernel Linux and filesystem including
applications and libraries).

**WARNING** this command can take several hours according to your internet connection

```bash
make
```
The result of the compilation is an image of the sdcard created in `output/images/sdcard.img`.

### flash the SD card
After build is completed, an **sdcard.img** is generated in *output/images*
directory.

Insert a sdcard and get its dev name with:
```
lsblk
```

It should be like `/dev/sdX`.

**WARNING** Be sure to correctly identify your sdcard. If not, you could erase your local data. Just
to make sure you read the warning properly:
<span style="color:red">**NOTE:
This step will destroy all current content of /dev/xxx. So, great care must be
taken about this. dmesg will help check the name of the SD card interface.**</span>

This disk image is flashed on a micro-SD card by using:
```bash
sudo dd if=output/images/sdcard.img of=/dev/yourSdCard bs=4M
```
where **/dev/yourSdCard** is usually **/dev/sdb** or **/dev/mmcblk0**

Once the image has been transferred, insert the sdcard on the target board (e.g. Redpitaya) and power on.
The green LED should be on, and the red LED will blink.

Once the target board (e.g. Red Pitaya) has booted, connect from the host computer through ssh:
```
ssh root@192.168.0.10
```
or by USB (com connector on Red Pitaya)
```
minicom -D /dev/ttyUSB0
```

Tweaks
------

### Password

By default, user is **root**, password **root**

#### Change using buildroot

It's possible to change password using ```make menuconfig```

```
System configuration -->
  (root) Root password
```

### Change at runtime

after logging in:
```bash
passwd
```
and follow instructions

### IP address
By default, all boards are configured with IP address 192.168.0.10. This value can
be changed by updating */etc/network/interfaces*. This file is located in the second
partition of the SD card;

The default configuration is:
```
auto eth0
iface eth0 inet static
    address 192.168.0.10
    netmask 255.255.255.0
    network 192.168.0.0
    broadcast 192.168.0.255
    gateway 192.168.0.2

```

For example, if the 192.168.10.x network is to be used:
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

ethernet MAC address is generates ramdomly (in fact it appears to be always the same). If
more than one *redpitaya* is to be used and if dynamic IP address allocation is used from
a DHCP server, the following line
```
ethaddr=xx:xx:xx:xx
```
has to be added in the **uEnv.txt** file, located in the first SD-card partition (accessed from the
Redpitaya <code>/mnt</code> directory after using <code>mount /dev/mmcblk0p1 /mnt</code>).

**Note: a sticker with the Official MAC address is glued on the *redpitaya*
ethernet connector.**

## Refs
- [buildroot manual](https://buildroot.org/downloads/manual/manual.html)
- [buildroot quick start](https://buildroot.org/downloads/manual/manual.html#_buildroot_quick_start)
