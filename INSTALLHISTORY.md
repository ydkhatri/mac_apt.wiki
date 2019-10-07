The INSTALLHISTORY plugin parses the /Library/Receipts/InstallHistory.plist file to get information about programs that have been installed. 

This plugin supports standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output ~/Acquisition.E01 <b>INSTALLHISTORY</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| ContentType | Content Type (if listed) of install. If no "Content Type" is listed, **ContentType** is "None"  |
| Date | Date/Time of install  |
| DisplayName | Displayed name of install  |
| DisplayVersion | Current version of install  |
| PackageIdentifiers | List of package identifiers  |
| ProcessName | Name of the Process <br/>**OS X Installer** : update/installation of OS<br/> **softwareupdated** : the App Store’s updater<br/> **storedownloadd** : App Store<br/> **Installer** : the Installer app |
| Source | Source file for install information |



[![](https://drive.google.com/uc?export=view&id=1rwVneCQnS1jFo42v8YPPvM0Q0D-KFP4o)](https://drive.google.com/uc?export=view&id=1rwVneCQnS1jFo42v8YPPvM0Q0D-KFP4o)
