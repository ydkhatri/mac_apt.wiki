The AUTOSTART plugin retrieves information for persistent and auto-start programs, daemons, and services. 


This plugin does not support standalone mode.

| Type | Path |
|---------------|------|
| Kernel Extension | /System/Library/Extensions/* <br/>/Library/Extensions/* |
| Daemon | /System/Library/LaunchDaemons/* <br/>/Library/LaunchDaemons/* |
| Agents | /System/Library/LaunchAgents/* <br/>/Library/LaunchAgents/* |
| Periodic | /private/etc/periodic/daily/* <br/>/private/etc/periodic/monthly/* <br/>/private/etc/periodic/weekly/* |
| Login Item / Apps To Relaunch At Login | /Users/{user}/Library/Preferences/(com.apple.loginitems.plist)(ByHost/com.apple.loginwindow.3FE1266D-6E79-538E-B66A-60A4B6902736.plist) |


## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>AUTOSTART</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| Type | Type of Auto-start service; **Kernel Extension, Agents, Daemon, Periodic, Launch Script, Login Item, Apps To Relaunch At Login** |
| Name | Name of Auto-start service  |
| User | User associated with the Auto-start service  |
| StartupType | Type of startup  |
| Disabled | (Boolean) Whether or not the auto-startup service is disabled  |
| AppPath | Path of the application the Auto-start service is associated with  |
| Source | Source file from which the autostart information was retrieved |

[![](https://drive.google.com/uc?export=view&id=1PpS_q07NdHfl00WAteE2_Ntc0lVyKfR7)](https://drive.google.com/uc?export=view&id=1PpS_q07NdHfl00WAteE2_Ntc0lVyKfR7)