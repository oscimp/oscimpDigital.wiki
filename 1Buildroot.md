# buildroot

[buildroot](http://www.buildroot.org) has two goals:
- building a full operating system for a target with a different architecture (ARM in the context of *oscimpDigital*);
- building a toolchain to allow users to [cross-compile](https://en.wikipedia.org/wiki/Cross_compiler) applications for the targeted hardware

In the context of *oscimpDigital* ecosystem, targets are based on ARM processors (*Zynq* or *SocFPGA*) while the host computer on which the user is working is most commonly running an AMD64 compatible processor : Buildroot is needed to cross-compile the operating system, to build the OscimpDigital drivers, libraries, and user applications. It will be assumed that the host computer is running a flavor of the Linux-based operating system.

Full buildroot compilation will take anything from half an hour to several hours depending on internet connection and computer speed, and requires about 8 GB of disk space for a basic setup.

## Structure

_Buildroot structure with an additional BR2_EXTERNAL repository to extend package list and/or boards configuration_

![brStruct](http://kmf2.trabucayre.com/br_struct.png)

Buildroot structure is always the same with:
- **configs**: directory where default boards configurations are stored
- **package**: directory containing many sub-directories with recipes to build libraries or applications
- **dl**: location where downloaded archives are stored
- **board**: contains a sub-tree with files, patches and documentation about boards
- **output**: contains a sub-tree populated by buildroot with some important directories :
  - **host**: everything mandatory to cross-compile (cross-compiler, libraries, tools used at build-time)
  - **target**: directory where final binaries are installed. Used to generate disk image.
  - **images**: Resulting files, with the most important being _sdcard.img_ (in red). This file will be used to flash the SD-card
  - **build**: buildroot working directory for the cross-compilation step

The right part of the figure shows an extension, with a similar structure. See below for more details.

## Setup

Buildroot supports a basic set of boards which does not include the Red Pitaya. To add
support for a target board which is not officially supported, an additional repository must be cloned. This
repository acts as a plugin for buildroot, providing a default configuration known to work with *oscimpDigital*. This type of plugin is called [BR2_EXTERNAL](https://buildroot.org/downloads/manual/manual.html#outside-br-custom)

### Prerequisites

*buildroot* has requirements (tools and libraries). They must be installed on the host development computer. To avoid duplicate documentation and an out-of-date list, install the mandatory packages indicated in the [Buildroot documentation](https://buildroot.org/downloads/manual/manual.html#requirement) before going any further.

### Download the buildroot archive
Get the latest version of buildroot compatible. You can either download the last tarball [here](https://buildroot.org/downloads) or type the following command in a terminal :
```bash
wget https://buildroot.org/downloads/buildroot-YYYY.MM.R.tar.gz
tar -xf buildroot-YYYY.MM.R.tar.gz
```

Currently (March 1, 2021) YYYY.MM.R is 2020.11.1.

### Prepare board support for buildroot

Clone the extension repository, depending on the targeted board.

For Red Pitaya 14 & 16 bits:
```bash
git clone https://github.com/trabucayre/redpitaya.git
```

For zedboard, zc706, de0nanoSoc:
```bash
git clone https://github.com/trabucayre/buildroot-external.git
```
For the Red Pitaya, the default network configuration file is located here : `redpitaya/board/redpitaya/overlay/etc/network/interfaces`. This file is used to configure the network of your board on first boot. It assigns it the static ip address 192.168.0.10. You may want to modify it if you want to access your board through ssh on first boot, if you use multiple Red Pitayas, or if the ip address 192.168.0.10 is already used in your network.
You can find in [Trabucayre's readme](https://github.com/trabucayre/redpitaya/blob/master/README.md#ip-address) examples of static interfaces configurations.

### Environment configuration

To add support for the new boards through the **BR2_EXTERNAL** mechanism, the `sourceme.ggm` configuration file must be loaded with the ``source`` command. This command will add to your shell a variable named  $BR2_EXTERNAL, containing the path of the br2_external plugin downloaded at the previous step. This variable will be used during the build of buildroot.
Here is the command if you downloaded the _redpitaya_ git repository at the previous step :
```bash
source redpitaya/sourceme.ggm
```
If you want the variable to be automatically loaded each time you open a new terminal console, you can add the line <code>export BR2_EXTERNAL=/path/to/the/br2_external/directory</code> (i.e : `BR2_EXTERNAL=/home/user/git/redpitaya`) in your `~/.bashrc` configuration file. If you don't do this, make sure to run the `source` command above in _the same_ terminal console that you will use to build buildroot. Else, you won't be able to use the BR2_EXTERNAL plugin.

Now, go to the Buildroot directory.

```bash
cd buildroot-YYYY.MM.R
```
Launch configuration of buildroot using:

- for 14-bit Red Pitaya
```bash
make redpitaya_defconfig
```
- for 16-bit Red Pitaya
```bash
make redpitaya16_defconfig
```
- for zedboard
```bash
make zedboard_defconfig
```
- for zc706
```bash
make zc706_defconfig
```
- for de0nanoSoc
```bash
make de0nanosoc_defconfig
```

### Change default configuration / add additional packages

All libraries, tools and applications in *buildroot* are called packages.

The default configuration can be modified by adding packages which will be found in the *firmware* of the board.
This is can be done using the command :
```bash
make menuconfig
```
- arrows are used to move between menus
- **enter** is used to open a sub-menu
- **space** is used to enable/disable a package
- **esc** is used to exit a sub-menu or to go back in quit the `menuconfig` command.

For example, if you want to use Python and the associated web server Remi, you can add the following packages :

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
