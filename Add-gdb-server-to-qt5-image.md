# Add these line to qt5-imgae.bb

IMAGE_FEATURES += "splash package-management debug-tweaks"
REMOTE_DEBUGGING = " \
    gdbserver \
    openssh-sftp-server \
"

IMAGE_INSTALL +=   ${REMOTE_DEBUGGING} 

# The result:

SUMMARY = "A Qt5 development image"
HOMEPAGE = "http://www.jumpnowtek.com"

require console-image.bb

IMAGE_FEATURES += "splash package-management debug-tweaks"
REMOTE_DEBUGGING = " \
    gdbserver \
    openssh-sftp-server \
"

QT_DEV_TOOLS = " \
    qtbase-dev \
    qtbase-mkspecs \
    qtbase-tools \
    qtserialport-dev \
    qtserialport-mkspecs \
"

QT_TOOLS = " \
    qtbase \
    qtbase-plugins \
    qtserialport \
    qt5-env \
"

FONTS = " \
    fontconfig \
    fontconfig-utils \
    ttf-bitstream-vera \
"

TSLIB = " \
    tslib \
    tslib-calibrate \
    tslib-conf \
"

IMAGE_INSTALL += " \
    ${FONTS} \
    ${QT_TOOLS} \
    qcolorcheck \
    ${REMOTE_DEBUGGING} \
    qfontchooser \
    qkeytest \
    qshowfonts \
    ${TSLIB} \
    tspress \
"

export IMAGE_BASENAME = "qt5-image"

# Clean and build
bitbake -c cleanssate qt5-image
bitbake qt5-image