# Encrypted Disk images
mac_apt currently does not process encrypted images. For APFS encrypted images, it is recommended to use the [apfs-fuse](https://github.com/sgan81/apfs-fuse) project to mount your encrypted images, then run mac_apt to process it by pointing it to the mounted disk (using the MOUNTED option). It is recommended to run apfs-fuse on a 64bit machine.

# Dirty APFS volumes
A volume is 'dirty' if it was not properly unmounted when the machine or disk was shutdown. This usually happens as a result of 'pulling the plug' (forceful shutdown) or unplugging a running (mounted) disk. Sometimes (not very often) this may occur even though the computer appeared to shutdown normally! 

In such cases, APFS must then be recovered using checkpoints before it is usable/readable. This functionality is currently being built and is not available yet (but will be soon). Try the apfs-fuse project mentioned above or use another mac to mount your image, then process with mac_apt.

# MOUNTED (Live) mode
If using the MOUNTED option, you will need to run mac_apt with `sudo` in order for it to access system files and protected folders.  

# MOUNTED (Live) Mojave volumes
If you are using the MOUNTED option to process the local disk on macOS Mojave (10.14.x), then in addition to running as `sudo`, you also have to provide **Terminal** full access to your disk by going to   

> System Preferences -> Security & Privacy -> Privacy -> Full Disk Access 

and adding **Terminal** to the list of applications allowed.
You can read more about it [here](http://osxdaily.com/2018/10/09/fix-operation-not-permitted-terminal-error-macos/).

# Other Errors
If you get an error regarding `IntEnum` or `IntFlag`, it means you have the old enum34 module installed. You will need to uninstall it to proceed using ```pip uninstall enum34```

# Plugin Errors
Plugin related issues are listed here.