The SPOTLIGHTSHORTCUTS plugin gets information about documents and applications that were launched from the Spotlight Search bar after the user entered a search term and clicked _enter_ (or clicked on the resulting app/doc icon). This information is parsed from _/Users/{USER}/Library/Preferences/com.apple.spotlight.plist_. 

This plugin supports standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>SPOTLIGHTSHORTCUTS</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| User | User account name. |
| UserTyped | Value that the user entered in search bar to access application.  |
| DisplayName | Name displayed with the associated application.  |
| LastUsed | Date/Time the application was last used.  |
| URL | URL address of the application (in web browser or location on host machine)  |
| Source | Source file from which Spotlight Shortcut information was retrieved.  |


[![](https://drive.google.com/uc?export=view&id=1Hfad9WIcUOoAuuyi1n26JYoC09KOkbhh)](https://drive.google.com/uc?export=view&id=1Hfad9WIcUOoAuuyi1n26JYoC09KOkbhh)
