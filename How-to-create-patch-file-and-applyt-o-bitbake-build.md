https://community.nxp.com/docs/DOC-95252

#1 Modify source /home/metran/Quyen/imx8m-fsl-bsp/build-emcraft-wl/tmp/work/aarch64-mx8mq-poky-linux/qtwayland/5.9.4+gitAUTOINC+7ed01d849a-r0

#2 git add /source

#3 commit

#4 create patch: git format-patch - 1

Basically, you can create patch with normal/context/unified format

#5 create layer

#6 modify .bbappend file to instruct bitbake use the patch
Ex: /home/metran/Quyen/imx8m-fsl-bsp/sources/meta-fsl-bsp-release/imx/meta-sdk/recipes-qt5/qt5

#7 know issue: patch hunk failed ===> resolve conflict patch. 