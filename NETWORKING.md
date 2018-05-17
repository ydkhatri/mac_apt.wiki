The NETWORKING plugin gets network interface and DHCP related information. The output of this plugin and is split into three parts. Each is explained below along with the corresponding file that is parsed. There are many places where artifacts are pulled from. See below for details.
 
| Artifact  | File Path |
| ------------- | ------------- |
| Interface | /Library/Preferences/SystemConfiguration/preferences.plist |
| Connected Interfaces | /Library/Preferences/SystemConfiguration/NetworkInterfaces.plist |
| IPAddress | /private/var/db/dhcpclient/DUID_IA.plist |
| DHCP Leases | /private/var/db/dhcpclient/leases/en1-1,ac:7f:3e:f3:87:97


This plugin does not support standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>NETWORKING</b></pre>

## Output (Incomplete)

| Field Name  | Notes |
| ------------- | ------------- |
| Interface | -  |
| MAC_Address | -  |
| IPAddress | -  |
| LeaseLength | -  |
| LeaseStartDate | -  |
| PacketData| -  |
| RouterHardwareAddress | -  |
| RouterIPAddress | -  |
| SSID | -  |
| Source | -  |

Each item listed below is an individual sheet/table. All are included when running this plugin.

### NetworkingDHCP

[![](https://drive.google.com/uc?export=view&id=1ApXP4YBeg2J73-jOLC6fQG5ZSOGfMLcb)](https://drive.google.com/uc?export=view&id=1ApXP4YBeg2J73-jOLC6fQG5ZSOGfMLcb)


### NetworkingInterfaces*

[![](https://drive.google.com/uc?export=view&id=1V5-wJh914ApBNHIXImVrSY5JcxcL1xcv)](https://drive.google.com/uc?export=view&id=1V5-wJh914ApBNHIXImVrSY5JcxcL1xcv)


### NetworkingInterfaceDetails*

[![](https://drive.google.com/uc?export=view&id=1l4AtmllGkbBNwj_Iy0CLIAR_kOMKMbJP)](https://drive.google.com/uc?export=view&id=1l4AtmllGkbBNwj_Iy0CLIAR_kOMKMbJP)


*Incomplete output.