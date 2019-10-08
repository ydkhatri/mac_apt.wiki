The DOMAINS plugin retrieves information about ActiveDirectory Domain(s) that this Mac is connected to, from the file, the path, "*/Library/Preferences/OpenDirectory/Configurations/Active Directory/". The output of running this plugin is the "Domain_ActiveDirectory" file with Active Directory Domain information, in addition to an "Export" folder containing plists of User and Domain information. If the "/Active Directory" folder does not exist, the plugin does not output the "Domain_ActiveDirectory" file nor the "DOMAIN" plists.


This plugin supports standalone mode.

## Sample Usage
<pre>$ python mac-apt.py -x -o ~/Case_Output E01 ~/Acquisition.E01 <b>DOMAINS</b></pre>

## Output

| Field Name  | Notes |
| ------------- | ------------- |
| node name | Name/Directory of the Domain |
| trustaccount | |
| trustkerberosprincipal | |
| trusttype | |
| allow multi-domain | |
| cache last user logon | |
| domain | |
| forest | |
| trust domain | |
| source | Source file from which the Active Directory information was retrieved |

### DOMAINS
[![](https://drive.google.com/uc?export=view&id=1YSS-aRB-WeFoNFDxYjbMNJqZLaO9B-C-)](https://drive.google.com/uc?export=view&id=1YSS-aRB-WeFoNFDxYjbMNJqZLaO9B-C-)