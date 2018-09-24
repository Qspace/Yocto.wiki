Welcome to the Yocto wiki!

Basically, I follow the instruction in this link below for built QT5 image for BBB
https://jumpnowtek.com/beaglebone/BeagleBone-Systems-with-Yocto.h

# Prepare the build environment
Yocto use Python 2.7. Ubuntu 16.04 already installed Python 3.
We need in stall Python 2.7 follow this link:
https://letmespeakweb.wordpress.com/2016/08/15/how-to-install-python-2-7-10-on-ubuntu-16-04/

**Optional: Install full version of vim editor**

https://www.simplified.guide/ubuntu/install-vim

sudo apt remove -y vim-tiny

sudo apt update

sudo apt install -y vim

#Know issue meet
## parse error when change bbb-layer.conf file
ndicates that you lacks an ending " in your definition of BBLAYERS in conf/bblayers.conf

## Fetching error

https://wiki.dave.eu/index.php/Working_with_the_Yocto_build_system

**Manual download packet**

Ex:
wget http://dev.gateworks.com/sources/evtest-1.25.tar.bz2

**Copy packet to download sources dir**

cp evtest-1.25.tar.bz2 downloads/

touch downloads/evtest-1.25.tar.bz2.done

**Re-buid**

Ex

bitbake gateworks-image-multimedia
