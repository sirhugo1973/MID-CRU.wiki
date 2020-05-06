`sudo apt install build-essential autoconf bison flex texinfo \
     help2man gawk libtool libncurses5-dev python3-dev \`
     python3-distutils git

`git clone http://github.com/crosstool-ng/crosstool-ng`

`cd crosstool-ng`
`./bootstrap`
`./configure --enable-local`
`DEFCONFIG=samples/armv8-rpi3-linux-gnueabihf/crosstool.config ./ct-ng defconfig`
`./ct-ng build`