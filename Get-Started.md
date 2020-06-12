1. Create a directory in C:\ named bv-teams

2. Put files ad pictures into same folder with the three scripts CopyTeamsBG, CopyTeamsBGuninstall, and detection script

3. Download WinApp32 Compiler from here - https://github.com/microsoft/Microsoft-Win32-Content-Prep-Tool

4. Run the Intune Content prep tool to create the Intunewin File:IntuneWinAppUtil.exe -c C:\intune\bv-teams -s C:\intune\bv-teams\copyTeamsBackground.ps1 -o C:\intune\bv-teams\TeamsBackgroundImg -q

5. Open http://Endpoint.microsoft.com Login and add an App:

6. Select your Intunewin File

Next and add your Commands to Run the PowerShell script for the copy and the uninstall

7. powershell.exe -executionpolicy bypass -file .\copyTeamsBG.ps1
powershell.exe -executionpolicy bypass -file .\copyTeamsBGuninstall.ps1 
Be Sure To Select the Install behavior = User

8. Use the Detections Script to check the Images on the right place for Teams

9. Create an AAD Group to test the Package you just created

10. Have a Look at your Computer:
Logs-Folder:  C:\ProgramData\Microsoft\IntuneManagementExtension\Logs
Log: IntuneManagementExtension.log

11. Check the Endpoint Portal for Success
