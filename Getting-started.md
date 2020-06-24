Documentation of how to setup the host computer for running OscimpDigital. Before compiling the OscimpDigital folder content (lib for generating ARM libraries and tools for generating the tools running on the host) one must make sure a properly installed Buildroot environment is available. See the documents accessible from the menu on the right of this page for the various information describing the [installation of Buildroot](https://github.com/oscimp/oscimpDigital/wiki/1Buildroot) and the BR2_EXTERNAL additional board and package supporting the Redpitaya.
Once buildroot is installed, OscimpDigital is ready to be [compiled](https://github.com/oscimp/oscimpDigital/wiki/2Prepare).

OscimpDigital aimed at being mostly platform/vendor independent so that that the Zynq based [PlutoSDR](https://github.com/oscimp/oscimpDigital/wiki/49PlutoSDR) is used as a demonstration of how to add custom functionalities to an existing bitstream. Nevertheless, it is assumed that the vendor specific synthesis tools are properly installed (e.g. Vivado for Xilinx FPGAs).

Once the 4 steps described in the menus on the right column have been completed, you are ready to get started with the 
[tutorials](https://github.com/oscimp/oscimpDigital/tree/master/doc/tutorials) which should be completed sequentially since each
one is dependent knowledge acquired in the previous one.