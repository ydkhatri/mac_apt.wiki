The NOTIFICATIONS plugin parses data from a SQLite database file located at the paths below. The location for this database has changed after Yosemite. 

| Description | Path |
|---------------|------|
|  Recent Applications from each user's applications (ElCapitan +)| /Users/{USER}/Library/Application Support/com.apple.sharedfilelist/com.apple.LSSharedFileList.ApplicationRecentDocuments/* |
| NSNavRecentPlaces and SGTRecentFileSearches | /Users/{USER}/Library/Preferences/.GlobalPreferences.plist |
| FXDesktopVolumePositions and FXRecentFolders | /Users/{USER}/Library/Preferences/com.apple.finder.plist |
| systemitems.volumeslist and favoriteservers | /Users/{USER}/Library/Preferences/com.apple.sidebarlists.plist |

 
This plugin supports standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>RECENTITEMS</b></pre>

## Output 

| Field Name  | Notes |
| ------------- | ------------- |
| Type | -  |
| Name | -  |
| URL | -  |
| Info | -  |
| User | -  |
| Source | -  |

[![](https://drive.google.com/uc?export=view&id=1XJoQ4V_RiFwW3Vyfglsq4D5iePeBP6MK)](https://drive.google.com/uc?export=view&id=1XJoQ4V_RiFwW3Vyfglsq4D5iePeBP6MK)