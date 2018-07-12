# Encrypted Disk images
mac_apt currently does not process encrypted images. For APFS encrypted images, it is recommended to use the [apfs-fuse](https://github.com/sgan81/apfs-fuse) project to mount your encrypted images, then run mac_apt to process it by pointing it to the mounted disk (using the MOUNTED option).

# Dirty APFS volumes
A volume is 'dirty' if it was not properly unmounted when the machine or disk was shutdown. This usually happens as a result of 'pulling the plug' (forceful shutdown) or unplugging a running (mounted) disk. Sometimes (not very often) this may occur even though the computer appeared to shutdown normally! 

In such cases, APFS must then be recovered using checkpoints before it is usable/readable. This functionality is currently being built and is not available yet (but will be soon). Try the apfs-fuse project mentioned above or use another mac to mount your image, then process with mac_apt.