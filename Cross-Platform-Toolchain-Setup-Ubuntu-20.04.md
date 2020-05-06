# Cross-Platform Toolchain Setup

1. `sudo apt install build-essential autoconf bison flex texinfo help2man gawk libtool libncurses5-dev python3-dev python3-distutils git`

2. `git clone http://github.com/crosstool-ng/crosstool-ng`

3. `cd crosstool-ng`
4. `./bootstrap`
5. `./configure --enable-local`

Crosstool-NG can build many different combinations of toolchains. To make the initial configuration easier, it comes with a set of samples that cover many of the common use-cases. You begin by running `./ct-ng list-samples` to find a good base configuration to work from. If there isn't an exact fit, use a generic target, arm-unknown-linux-gnueabi. You select it as shown, running distclean first to make sure that there are no artifacts left over from a previous build: `./ct-ng distclean`

6. * `DEFCONFIG=samples/armv8-rpi3-linux-gnueabihf/crosstool.config` (Raspberry Pi 3)
   * `DEFCONFIG=samples/arm-unknown-linux-gnueabihf/crosstool.config` (QEMU)

At this point, you can review the configuration and make changes using the
configuration menu command menuconfig : `./ct-ng menuconfig`

There are two configuration changes that I would recommend you make at this
point:
In Paths and misc options, disable Render the toolchain read-only
( CT_INSTALL_DIR_RO )
In Target options | Floating point, select hardware (FPU) ( CT_ARCH_FLOAT_HW )
   
7. `./ct-ng defconfig`
8. `./ct-ng build`

The build will take about half an hour, after which you will find your toolchain is
present in ~/x-tools/arm-<toolchain>-linux-gnueabihf.

The ARM Cortex A8 toolchain is in the directory ~/x-tools/arm-<toolchain>-linux-
gnueabihf/bin . In there you will find the cross compiler, arm-<toolchain>-linux-gnueabihf-
gcc . To make use of it, you need to add the directory to your path using the
following command:
`PATH=~/x-tools/arm-<toolchain>-linux-gnueabihf/bin:$PATH`