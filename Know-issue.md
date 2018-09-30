Bitbake command not found

Re-run
source poky-sumo/oe-init-build-env ~/bbb/build

# Cannot open root device "nfs" unknow block

Please refer to the following

CONFIG_NETWORK_FILESYSTEMS=y

CONFIG_NFS_FS=y

CONFIG_NFS_V2=y

CONFIG_NFS_V3=y

# CONFIG_NFS_V3_ACL is not set

CONFIG_NFS_V4=y

# CONFIG_NFS_SWAP is not set

# CONFIG_NFS_V4_1 is not set

CONFIG_ROOT_NFS=y

# CONFIG_NFS_USE_LEGACY_DNS is not set

CONFIG_NFS_USE_KERNEL_DNS=y

CONFIG_NFSD=m


#Tip
Use ? on Kcongig menu to find a symbol