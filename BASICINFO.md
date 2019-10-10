The BASICINFO plugin collects basic Operating system, hardware and file system details relating from the image. It provides partition sizes, names, types, offsets, and what partitions contain macOS.

This plugin does not support standalone mode.

This plugin pulls information from various sources depending on the information being pulled.

| macOS Version | Path |
|---------------|------|
| Mountain Lion, Mavericks, Yosemite, El Capitan, Sierra, High Sierra, Mojave | /Library/Preferences/.GlobalPreferences.plist <br/>/Library/Preferences/SystemConfiguration/preferences.plist <br/>/private/var/folders/zz/zyxvpxvq6csfxvn_n00000sm00006d/C/consolidated.db <br/>/System/Library/CoreServices/SystemVersion.plist <br/>/private/etc/localtime<br/>/Library/Preferences/com.apple.loginwindow.plist |


## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>BASICINFO</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| INFO_TYPE | Type of Info being pulled (see table below) |
| Name | Name of the specific field being pulled |
| Data | Value associated with the field |
| Description | Description of the field |
| Source | Source of information being pulled  |

| INFO_TYPE Types  | Notes |
| ------------- | ------------- |
| SYSTEM | System Information <br/>  * **OSX Version** : current OS version <br/>  * **HostName** : hostname of computer <br/>  * **LocalHostName** : name of localhost <br/>  * **ComputerName** : name of computer |
| HARDWARE | Hardware Information <br/>  * **Mac Serial Number** : hardware serial number <br/>  * **Model** : Mac hardware Model |
| TIMEZONE | Timezone and Location Information <br/>  * **SelectedCity.CountryCode** : country code of the country that the computer's city is located in <br/>  * **SelectedCity.Latitude** : latitude of the city the computer is located in <br/>  * **SelectedCity.Longitude** : longitude of the city the computer is located in <br/>  * **SelectedCity.Name** : name of city <br/>  * **SelectedCity.RegionalCode** : state abbreviation <br/>  * **SelectedCity.TimeZoneName** : name of the timezone <br/>  * **SelectedCity.Version** : version of timezone <br/>  * **TimeZone Set** : name of timezone set on machine <br/> |
| USER-LOGIN | User-login Information <br/>  * **lastUser** : last user-login action <br/>  * **lastUserName** : last user logged in <br/>  * **GuestEnabled** : (Boolean) whether or not Guest accounts are enabled on computer <br/>  * **lastLoginPanic** : absolute time of last login panic <br/> |
| HFS | File System / Volume Information <br/>  * **Block Size** : Volume block size (internal) <br/>  * **Created date** : Volume created date (local time) <br/>  * **Last Modified date** : Volume last modified date <br/>  * **Last Checked date** : Volume last checked for errors  <br/>  * **Last Backup date** : Volume last backup date <br/>  * **Last Mounted Version** : Version of the last mounted file system <br/>  * **HFSX status** : (Boolean) Whether or not the volume is HFSX <br/>  * **HFS version** : Volume version <br/>  * **Number of Files** : Volume's total files <br/>  * **Number of Folders** : Volume's total folders |




## Output 

[![](https://drive.google.com/uc?export=view&id=10l3fkFpp_oTNPDL6o5FxZdvxyvBcReXz)](https://drive.google.com/uc?export=view&id=10l3fkFpp_oTNPDL6o5FxZdvxyvBcReXz)