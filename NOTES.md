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
| ID | Chronological ID assigned to the note  |
| Title | Title of Note (first line of content)  |
| Snippet | Text content within the note  |
| Folder | Folder the note is stored in  |
| Created | Timestamp of when the note was created <br/>Note: the cell may present the date/time as a string similar to "39:26.9" -- this is a truncated iteration of the time as MM:SS.S -- to view the entire date/time, click on the cell and read the formula bar  |
| LastModified | Timestamp of when the note was last modified <br/>Note: the cell may present the date/time as a string similar to "39:26.9" -- this is a truncated iteration of the time as MM:SS.S -- to view the entire date/time, click on the cell and read the formula bar |
| Data | All readable data within the note; includes Title, Snippet, and any other object (such as Attachment)  |
| AttachmentID | ID string of attachment, if applicable  |
| AttachmentPath | Original name of the attachment (if applicable), from "Media" subfolder to directory of NoteStore.sqlite  |
| AccountDescription | Which account the note is stored to, from <i>NotesV#.storedata</i>, if applicable; <br/><b>On My Mac</b> : stored locally <br/><b>iCloud</b> : stored on the iCloud <br/><b>None</b> : stored locally (duplicate "note" entry as those stored "On My Mac") |
| AccountIdentifier  | Account Identifier associated with the note; notes stored locally ("On My Mac") are labeled as "None" for Account Identifier; notes stored on iCloud have an associated Account Identifier  |
| AccountUsername | -  |
| Version | Version of the Notes Database that the information was found in. <br/>For example, El Capitan stores information of its notes in <i>NotesV6.storedata</i> and <i>NoteStore.sqlite</i>, so <b>Version</b> would be "V6" or "NoteStore", respectively |
| User | User Account the note is stored to  |
| Source | Source file that the information was retrieved from  |


[![](https://drive.google.com/uc?export=view&id=18T6WpjDfyDnFzzne-aXsCPEUNG9EN6El)](https://drive.google.com/uc?export=view&id=18T6WpjDfyDnFzzne-aXsCPEUNG9EN6El)