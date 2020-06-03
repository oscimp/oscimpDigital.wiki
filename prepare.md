## Prerequisites

### Buildroot

Using a Zynq or an SoCFGPA mean to deal with the FPGA part, but also with the CPU part.
This why, before configuring *oscimpDigital* Environment, it's mandatory to prepare the operating system for the targeted board, 
and a [cross-compiler](https://en.wikipedia.org/wiki/Cross_compiler) used to build driver, library and userspace application. See [buildroot](buildroot) page for more informations about this topic.

### Prepare development station

Terminal access to the board may be done through serial port or by ssh:
- for the first case a tool like *minicom*, *screen* or *kermit* must be
  installed
- for the second case *openssh* must be installed

The default way to access bistream, applications and drivers is through an NFS
shared directory. First *nfs-kernel-server* must be installed in the host
computer and */etc/exports* must be configured with something like
```bash
/nfs/yourboardname *(rw,no_root_squash,sync,no_subtree_check)
```
## Download

To download this repository and submodules in one command, you need to use
```bash
git clone --recursive https://github.com/oscimp/oscimpDigital.git
```

Or
```bash
git clone https://github.com/oscimp/oscimpDigital.git
cd oscimpDigital
git submodule init
git submodule update
```
to 1/ clone oscimpDigital and 2/ add submodule contents.

## Update

To update repositories you need to use
```bash
git pull
git submodule update
```

## Configure environnement

All required informations are provided by sample.sh.sample. This file take all used env variable and need to be fixed according to your environment

```bash
# define the board being used. Must be adapted to either:
# plutosdr for the Xilinx Zynq-based ADI PlutoSDR board
# redpitaya for the Xilinx Zynq-based 14-bit legacy Red Pitaya board
# redpitaya16 for the new Xilinx Zynq-based 16-bit Red Pitaya board
# de0nansoc for the Altera/Intel Terrasic DE0Nano SoC
export BOARD_NAME=

#define Buildroot location
export BR_DIR=

# define target IP
# 192.168.0.10 for RedPitaya
# 192.168.2.1 for PlutoSDR
export IP=

#only mandatory for plutosdr
#export ADI_HDL_DIR=

# define where to install apps, drivers, etc
export OSCIMP_DIGITAL_NFS=/nfs

OSCIMP_DIGITAL=$(cd `dirname "${BASH_SOURCE[0]}"` && pwd)
source $OSCIMP_DIGITAL/app/setenv.sh        # defines $OSCIMP_DIGITAL_APP
source $OSCIMP_DIGITAL/fpga_ip/setenv.sh    # defines OSCIMP_DIGITAL_IP
source $OSCIMP_DIGITAL/lib/setenv.sh        # OSCIMP_DIGITAL_LIB
source $OSCIMP_DIGITAL/linux_driver/setenv.sh

export PATH=$PATH:$OSCIMP_DIGITAL_APP/tools/module_generator:$OSCIMP_DIGITAL_IP/tools/

# /!\ locale settings for Vivado (uses '.' as separator, as opposed to the French ',')
export LANG=en_US.UTF-8
# /!\ check /etc/locale.gen: en_US.UTF-8 UTF-8 must be UNcommented. If it was commented:
#     remove comment and execute as root locale-gen
```

Most important informations are:
* **BOARD_NAME** used to determine target board and adapt behavior
* **BR_DIR** this variable provides link to the buildroot. Mandatory to build drivers, library and userspace applications


Some others are less important but must described:
* **NFS_DIR**: a solution to share bitstream and binaries, is to use [NFS (Network File System](https://en.wikipedia.org/wiki/Network_File_System).
By using this it's possible to share a directory located in your development station, this directory (and subdirectories) will be available from your target platform.


## library

Why a correctly configured settingsxxx.sh, and after

```bash
source /somewhere/oscimpDigital/settingsxxx.sh
```

Go to subdirectory lib to build them with just
```bash
make
```

This directory now contains two files, the first with **.so** extension, the second with a **.a** extension

There are two solution to install/reinstall library:
1. before SD card flash
```bash
make install
```
This need, in buildroot root directory to re-use `make` to update the *sdcard.img*
2. in runtime
```bash
make install_ssh
```
This solution needs to have IP configured, and ask for root password (usually **root**).

## drivers

As for library you need to have all required shell variables.

Go to fpga_driver directory and do:
```bash
make install
```
This command will build all drivers and install them in directory called *modules* bellow the directory pointed by `$OSCIMP_DIGITAL_NFS/$BOARD_NAME`.

## module_generator

*module_generator* is a tool used to populate the CPU part of a project (see [gettingStarted](axi2led) for an example). This tools is available in oscimpDigital/app/tools/module_generator,
see [README](https://github.com/oscimp/app/blob/5efdc4da2ca1bf6bfd02ab6dbf13440dc5dc268b/tools/module_generator/README.md) for details on howto build them.