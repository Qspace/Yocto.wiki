# Check kernel recipe to find the location of original defconfig file

Ex for Emcraft kernel recipe

do_subst_cfg() {
        cp -a ${WORKDIR}/*.dts ${S}/arch/arm64/boot/dts/
        cp -a ${WORKDIR}/imx8m-som.kernel ${S}/arch/arm64/configs/defconfig
}

# For linux-imx build, kernel configuration installs as defconfig

# **For BBB**
https://jumpnowtek.com/beaglebone/Working-on-the-BeagleBone-kernel.html

### Restart bitbake build environment

-For EA Yocto
 source setup-environment build_dir

### Menuconfig

bitbake -c menuconfig virtual/kernel

The .config file store in ~/Documents/BBB/YoctoWs/bbb-local/tmp-sumo/work/beaglebone-poky-linux-gnueabi/linux-stable/4.9.128-r0/build

### Update new config file

cp .config to /bbb/meta-bbb/recipes-kernel/linux/linux-stable-4.9/beaglebone/defconfig

### Rebuild kernel

bitbake -c cleansstate virtual/kernel && bitbake virtual/kernel

#Rebuil## d all image

bitbake qt5....


# For Emcraft

### Restart bitbake build environment

-For EA Yocto
 source setup-environment build_dir

### Menuconfig

bitbake -c menuconfig virtual/kernel

The .config file store in ~/Quyen/imx8m-fsl-bsp/build-emcraft-wl/tmp/work/imx8m_som-poky-linux/linux-imx/4.9.88-r0/build
### Update new config file

cp .config to sources/meta-emcraft/recipes-kernel/linux/linux-imx/imx8m-som.kernel 

### Rebuild kernel

bitbake -c cleansstate virtual/kernel && bitbake virtual/kernel


# Emcraft Build kernel without bitbake

Go to /home/metran/Quyen/imx8m-fsl-bsp/build-emcraft-wl/tmp/work/imx8m_som-poky-linux/linux-imx/4.9.88-r0/
There is a Makefile to build kernel, you must setup environment with is needed for build kernel.


