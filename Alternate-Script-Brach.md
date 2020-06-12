Use the alternate-script branch

Paste this script into powershell and alter THE HTTPS:// string as well as the file names for uploading to the folder:

Get-ChildItem "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\" 
Invoke-WebRequest -Uri "https://i.imgur.com/string.png" -Outfile "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\pic1.png"

Get-ChildItem "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\" 
Invoke-WebRequest -Uri "https://i.imgur.com/string.png" -Outfile "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\pic2.png"

Get-ChildItem "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\" 
Invoke-WebRequest -Uri "https://i.imgur.com/string.png" -Outfile "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\pic3.png"

Get-ChildItem "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\" 
Invoke-WebRequest -Uri "https://i.imgur.com/string.png" -Outfile "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\pic4.png"

Get-ChildItem "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\" 
Invoke-WebRequest -Uri "https://i.imgur.com/string.png" -Outfile "$env:USERPROFILE\AppData\Roaming\Microsoft\Teams\Backgrounds\Uploads\pic5.png"