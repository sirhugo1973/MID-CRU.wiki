1. `sudo apt install build-essential autoconf bison flex texinfo help2man gawk libtool libncurses5-dev python3-dev python3-distutils git`

2. `git clone http://github.com/crosstool-ng/crosstool-ng`

3. `cd crosstool-ng`
4. `./bootstrap`
5. `./configure --enable-local`
6. `DEFCONFIG=samples/armv8-rpi3-linux-gnueabihf/crosstool.config` 
7. `./ct-ng defconfig`
8. `./ct-ng build`