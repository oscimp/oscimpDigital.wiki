# Xilinx Vivado

This installation will require about 28 GB in /opt partition.

Warning: on computers not setup to the English language, locales might not be appropriate
for running Vivado which will crash with no error message. Check `/etc/locale.gen`: `en_US.UTF-8 UTF-8` 
must be __UNcommented__. If it was commented: remove comment and execute as root `locale-gen`.

## Install Vivado HL WebPack 2019.2

We assume the user is registered with Xilinx, has a working password and access to the Download
area.

Download [Vivado 2019.2](https://www.xilinx.com/member/forms/download/xef.html?filename=Xilinx_Unified_2019.2_1106_2127_Lin64.bin)

Install *Vivado HL WebPack* and *Bootgen* which is part of the *SDK*.

As *root*

```
chmod +x Xilinx_Unified_2019.2_1106_2127_Lin64.bin
./Xilinx_Unified_2019.2_1106_2127_Lin64.bin
```

![Vivado installation](https://raw.githubusercontent.com/oscimp/oscimpDigital/master/doc/install_vivado.png)

![Vivado WebPack installation](https://raw.githubusercontent.com/oscimp/oscimpDigital/master/doc/install_vivado_webpack.png)

![Bootgen installation](https://raw.githubusercontent.com/oscimp/oscimpDigital/master/doc/install_bootgen.png)

Source your fresh Vivado install

```
source /tools/Xilinx/Vivado/2019.2/settings64.sh
```

Check the installation with:
```
vivado -version
bootgen
```