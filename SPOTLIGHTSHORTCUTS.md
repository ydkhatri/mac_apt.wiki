The SPOTLIGHTSHORTCUTS plugin pulls artifacts from _Users/{USER}/Library/Preferences/com.apple.spotlight.plist_. Data within this file contains links that were frequently used when performing a spotlight search. These are located right under the spotlight search box. 

This plugin supports standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>SPOTLIGHTSHORTCUTS</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| User | -  |
| UserTyped | -  |
| DisplayName | -  |
| LastUsed | -  |
| URL | -  |
| Source | -  |

Each item listed below is a tab. All are included when running this plugin.

[![](https://drive.google.com/uc?export=view&id=1Hfad9WIcUOoAuuyi1n26JYoC09KOkbhh)](https://drive.google.com/uc?export=view&id=1Hfad9WIcUOoAuuyi1n26JYoC09KOkbhh)
