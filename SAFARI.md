The SAFARI plugin gets Browser History, Topsites (frequently visited sites), Bookmarks, Downloaded file listing, Last session info, Extension and Reading List data from several plist and database files listed at the paths below. It also gets some preferences and last used settings such as recent searches and application launch times.

| macOS Version | Path |
|---------------|------|
| Lion, Mtn Lion, Mavericks, | /Users/{USER}/Library/Safari/* |
| Yosemite, ElCap, Sierra, High Sierra | /Users/{USER}/Library/Preferences/com.apple.safari.plist |

This plugin supports standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>SAFARI</b></pre>

## Output ??

| Field Name  | Notes |
| ------------- | ------------- |
| Type | -  |
| Name_or_Title | -  |
| URL | -  |
| Date | -  |
| Other_Info | -  |
| User | -  |
| Source | -  |

[![](https://drive.google.com/uc?export=view&id=1uj5Pw85OG7k43b1lnUb4eaKhSGt5HBOP)](https://drive.google.com/uc?export=view&id=1uj5Pw85OG7k43b1lnUb4eaKhSGt5HBOP)