# MOUNTED (Live) mode
If using the MOUNTED option, you will need to run mac_apt with `sudo` in order for it to access system files and protected folders.  

# MOUNTED (Live) Mojave volumes
If you are using the MOUNTED option to process the local disk on macOS Mojave (10.14.x), then in addition to running as `sudo`, you also have to provide **Terminal** full access to your disk by going to   

> System Preferences -> Security & Privacy -> Privacy -> Full Disk Access 

and adding **Terminal** to the list of applications allowed.
You can read more about it [here](http://osxdaily.com/2018/10/09/fix-operation-not-permitted-terminal-error-macos/).

# Other Errors
If you get an error regarding `IntEnum` or `IntFlag`, it means you have the old enum34 module installed. You will need to uninstall it with the following command:  
```pip uninstall enum34```

# VC++ Redistributable dependency
Some of the code has a VC++ dll dependency, so you may need to download and install [Microsoft Visual C++ 2015 Redistributable package](https://www.microsoft.com/en-in/download/details.aspx?id=48145).

# Plugin Errors
Plugin related issues are listed [here](https://github.com/ydkhatri/mac_apt/wiki/Plugin-Issues).