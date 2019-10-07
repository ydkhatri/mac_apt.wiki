The AUTOSTART plugin retrieves information for persistent and auto-start programs, daemons, and services. 
This plugin does not support standalone mode.

| Type | Path |
|---------------|------|
| Kernel Extension | /System/Library/Extensions <br/>/Library/Extensions |
| Daemon | /System/Library/LaunchDaemons <br/>/Library/LaunchDaemons |
| Agents | /System/Library/LaunchAgents <br/>/Library/LaunchAgents |
| Periodic | /private/etc/periodic/daily <br/>/private/etc/periodic/monthly <br/>/private/etc/periodic/weekly |


## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>AUTOSTART</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| Type | -  |
| Name | -  |
| User | -  |
| StartupType | -  |
| Disabled | -  |
| AppPath | -  |
| Source | Source file from which the autostart information was retrieved |

[![](https://drive.google.com/uc?export=view&id=1PpS_q07NdHfl00WAteE2_Ntc0lVyKfR7)](https://drive.google.com/uc?export=view&id=1PpS_q07NdHfl00WAteE2_Ntc0lVyKfR7)