The BASHSESSIONS plugin collects terminal history and sessions from users. The plugin pulls the _.sh_history_ file for the root and the _.bash_history_ file from every user's profile folder. For macOS El Capitan and higher, it will also parse the bash session contained in the ~/.bash_sessions folder for each user. Read more about how this is interpreted [here](https://www.swiftforensics.com/2018/05/bash-sessions-in-macos.html).

This plugin does not support standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>BASHSESSIONS</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| Source_Type | Bash_Session or Bash_History |
| Session_Start | Timestamp when session (terminal) windows was launched  |
| Session_End | Timestamp when session was closed |
| new_content | Content from this session |
| all_content | All previous session content + this session content |
| User | User who launched terminal |
| Session_GUID | UUID for session |
| Source | Source File |

[![](https://drive.google.com/uc?export=view&id=19NCKfR8e5Gn6AABBSvgS6QRHIgmkVx1n)](https://drive.google.com/uc?export=view&id=19NCKfR8e5Gn6AABBSvgS6QRHIgmkVx1n)
Output shown above is incomplete.
