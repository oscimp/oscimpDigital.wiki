## Prerequisites

### Buildroot

Using a Zynq or an SoCFGPA means dealing with the FPGA part, but also with the CPU part.
This why, before configuring the *oscimpDigital* environment, preparing the operating system for the targeted board is mandatory, including by providing a [cross-compiler](https://en.wikipedia.org/wiki/Cross_compiler) 
to build drivers, libraries and userspace applications. See the [buildroot](buildroot) page for detailed information about this topic.

### Prepare development station

Terminal (command line interface) access to the board is achieved through a serial port or by ssh:
- for the first case a tool like *minicom*, *screen* or *kermit* must be
  installed
- for the second case *openssh* must be installed

The default way to access bistreams, applications and drivers is through a NFS (Network File System)
shared directory. First *nfs-kernel-server* must be installed on the host
computer whose */etc/exports* must be configured with something like
```bash
/nfs/yourboardname *(rw,no_root_squash,sync,no_subtree_check)
```
## Download

Downloading this repository and submodules in one command is achieved with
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

To update repositories, run the following commands
```bash
git pull
git submodule update
```

## Configure environment

All environment variable information is provided by the sample.sh.sample bash script. This file provides all used env variables and needs to be tuned according to the local setup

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

Most important information are:
* **BOARD_NAME** used to determine target board and adapt behavior of Makefiles
* **BR_DIR** variable provides link to the buildroot directory. Mandatory to build drivers, library and userspace applications.

Additional variables are less important but must defined:
* **NFS_DIR**: a solution to share bitstream and binaries, is to use [NFS (Network File System](https://en.wikipedia.org/wiki/Network_File_System).
By using this variable, a directory located on the host system (personal computer) will be shared with the target (embedded) board. This directory (and subdirectories) will be available from your target platform.


## library

Once a properly configured settingsxxx.sh is available, and after

```bash
source /somewhere/oscimpDigital/settingsxxx.sh
```

go to the lib subdirectory to build all projets with
```bash
make
```

This directory now contains two files, the first with **.so** extension, the second with a **.a** extension

There are two solution to install/reinstall libraries:
1. before SD card flash
```bash
make install
```
This requires, in the buildroot root directory, to re-run `make` to update the *sdcard.img*
2. in runtime
```bash
make install_ssh
```
This solution requires to have IP configured, and will ask for a root password on the target board (usually **root**).

## drivers

As for libraries, you need to have all required shell variables.

Go to fpga_driver directory and execute:
```bash
make install
```
This command will build all drivers and install them in directory called *modules* bellow the directory defined by `$OSCIMP_DIGITAL_NFS/$BOARD_NAME`.

## module_generator

*module_generator* is a tool used to fill the CPU part of a project (see [gettingStarted](axi2led) for example). This tool is available in oscimpDigital/app/tools/module_generator,
see [README](https://github.com/oscimp/app/blob/5efdc4da2ca1bf6bfd02ab6dbf13440dc5dc268b/tools/module_generator/README.md) for details on how to build them.