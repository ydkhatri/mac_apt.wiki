The NOTES plugin gets data stored in the default Notes app that ships with macOS. The locations of the database vary depending on version of macOS and are listed below. For more information on how the data is interpreted, read the blog post [here](https://www.swiftforensics.com/2018/02/reading-notes-database-on-macos.html).

| macOS Version | Path |
|---------------|------|
| Mountain Lion | /Users/[user]/Library/Containers/com.apple.Notes/Data/Library/Notes/**NotesV1**.storedata |
| Mavericks | /Users/[user]/Library/Containers/com.apple.Notes/Data/Library/Notes/**NotesV2**.storedata |
| Yosemite | /Users/[user]/Library/Containers/com.apple.Notes/Data/Library/Notes/**NotesV4**.storedata |
| El Capitan | /Users/[user]/Library/Containers/com.apple.Notes/Data/Library/Notes/**NotesV6**.storedata |
| High Sierra | /Users/[user]/Library/Containers/com.apple.Notes/Data/Library/Notes/**NotesV7**.storedata |
| El Capitan | /Users/[user]/Library/Group Containers/group.com.apple.notes/NoteStore.sqlite |

Note: El Capitan has multiple locations for notes.


## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>NOTES</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| ID | -  |
| Title | -  |
| Snippet | -  |
| Folder | -  |
| Created | -  |
| LastModified | -  |
| Data | -  |
| AttachmentID | -  |
| AttachmentPath | -  |
| AccountDescription | -  |
| AccountIdentifier  | -  |
| AccountUsername | -  |
| Version | -  |
| User | -  |
| Source | -  |


[![](https://drive.google.com/uc?export=view&id=18T6WpjDfyDnFzzne-aXsCPEUNG9EN6El)](https://drive.google.com/uc?export=view&id=18T6WpjDfyDnFzzne-aXsCPEUNG9EN6El)