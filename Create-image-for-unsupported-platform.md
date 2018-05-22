**Any platform where images are not generated are unsupported platform. No support for any of them. This may or may not work**

You need to be under Linux with all tools needed to compile OpenWrt.

To test on any other platform (supported by OpenWrt with kernel 4.9 or 4.14):

```
git clone https://github.com/Ysurac/openmptcprouter-vps.git
cd openmptcprouter-vps
OMR_TARGET="myplatform" ./build.sh
```
Then select your arch in the menu and build it:
```
cd myplatform/source
make menuconfig 
make -j6
```