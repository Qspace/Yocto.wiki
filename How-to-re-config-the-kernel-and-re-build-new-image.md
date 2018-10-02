https://jumpnowtek.com/beaglebone/Working-on-the-BeagleBone-kernel.html

#Restart bitbake build environment

-For EA Yocto
 source setup-environment build_dir

#Menuconfig

bitbake -c menuconfig virtual/kernel

The .config file store in ~/Documents/BBB/YoctoWs/bbb-local/tmp-sumo/work/beaglebone-poky-linux-gnueabi/linux-stable/4.9.128-r0/build

#Update new config file

cp .config to /bbb/meta-bbb/recipes-kernel/linux/linux-stable-4.9/beaglebone/defconfig

#Rebuild kernel

bitbake -c cleansstate virtual/kernel && bitbake virtual/kernel

#Rebuild all image

bitbake qt5....
