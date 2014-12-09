![Cirrus Logic Logo](https://github.com/CirrusLogic/wiki-content/blob/master/logos/Cirrus%20Logic%20286.png)

# Building the code for the Element 14 Cirrus and Wolfson audio card

Last updated : Friday, 28 November 2014

This tutorial shows how to build a Raspberry PI kernel and install it on to your device. This tutorial assumes that you are building on a Linux machine as building on the Raspberry PI nativily is very slow.

Note: This has been tested with the lastest updates to Raspian as of the time of writing.
Download Raspian from [here](http://www.raspberrypi.org/downloads/).
To install Raspian follow the instructions [here](http://www.raspberrypi.org/documentation/installation/installing-images/README.md).

1) Download the Raspberry PI cross-compilers:

```
cd ~/bin
mkdir raspberrypi
cd raspberrypi
git clone https://github.com/raspberrypi/tools
```

2) Set CCPREFIX environment variable:
```
export CCPREFIX=/home/<user>/raspberrypi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin/arm-linux-gnueabihf-
${CCPREFIX}gcc -v
```
Note : Change ```<user>``` to your username

3) Download the Cirrus Raspberry PI kernel
```
cd ~
mkdir code
cd code
git clone https://github.com/CirrusLogic/rpi-linux.git
cd rpi-linux
```


4) Copy the config file from your Raspberry PI. This assumes your Raspberry PI is connected to the network and your know the ip address.
```
scp pi@<ip-addr>:/proc/config.gz .
gunzip -c config.gz > . config
```

Note : Change ```<ip-addr>``` to the ip-address of your Raspberry PI.

5) Create a .config file based on your Raspberry PI config downloaded in the previous step.
Note : If you have a really old kernel you may get asked a lot of config questions.
```
ARCH=arm CROSS_COMPLILE=${CCPREFIX} make oldconfig
```
6) Build the kernel and kernel modules
```
ARCH=arm CROSS_COMPILE=${CCPREFIX} make -j <num-cores>
ARCH=arm CROSS_COMPILE=${CCPREFIX} INSTALL_MOD_PATH=../modules make modules_install
```
Note : Where ```<num-cores>``` is the number of processor cores dedicated to the build

7) Upload the new kernel and modules to the Raspberry PI
```
cd /home/<user>/raspberrypi/tools/mkimage
./imagetool-uncompressed.py ~/<user>/code/rpi-linux/arch/arm/boot/zImage
scp kernel.img pi@<ip-addr>:/tmp
cd ~/<user>/code/modules
tar czf modules.tgz *
scp modules.tgz pi@<ip-addr>:/tmp
```
8) Install the kernel and modules on the Raspberry PI. Connect to your
Raspberry PI over SSH and do the following:
```
cd /
sudo mv /tmp/kernel.img /boot/
sudo tar xzf /tmp/modules.tgz
rm /tmp/modules.tgz
```
9) Add the Wolfson audio card module.
```
sudo nano /etc/modules 
```
Add the following lines to the file
```
snd-soc-rpi-wsp
```

10) Blacklist modules. There are certain modules that cause errors and warnings that should be blacklisted.
Connect to the Raspberry PI over SSH and do the following:
```
sudo nano /etc/modprobe.d/raspi-blacklist.conf
```
Add the following lines to the file
```
blacklist snd_soc_pcm512x
softdep arizona-spi pre: arizona-ldo1
```

11) Restart the Raspberry PI
sudo shutdown -r now

12) When the Raspberry PI reboots connect over SSH and run:
```
uname -a
```
This will display the new kernel version.
