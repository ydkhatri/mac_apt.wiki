The NOTIFICATIONS plugin parses data from a SQLite database file located at the paths below. The location for this database has changed after Yosemite. 

| macOS Version | Path |
|---------------|------|
| Snow Leopard, Lion, Mountain Lion, Mavericks | /Users/{USER}/Library/Application Support/NotificationCenter/<GUID>.db |
| Yosemite, El Capitan, Sierra | DARWIN_USER_DIR/com.apple.notificationcenter/db/db |
| High Sierra | DARWIN_USER_DIR/com.apple.notificationcenter/db2/db |

*DARWIN_USER_DIR path will be /private/var/folders/**xx/yyyyyyy**/0 where **xx/yyyyyyy** looks like a random string and is different for every user.
 
This plugin supports standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>NOTIFICATIONS</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| ID | -  |
| Date | -  |
| Shown | -  |
| Bundle | -  |
| AppPath | -  |
| UUID | -  |
| Title | -  |
| SubTitle | -  |
| Message | -  |
| SourceFilePath | -  |

Screenshot needed.