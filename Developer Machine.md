The following are required in a developer machine:
- Visual Studio Code
    - C# Extension
    - Powershell Extension
    - Bicep Extension
- Git
    - Connect to your Github account
- Docker for Desktop
    - For Windows: WSL2 is really a must
- DAPR (Latest Version)
- Powershell 7.x
    - `Install-Module -Name Az`
    - Connect to your Azure Account 
- Chromium-based Browser   

The following are optional:
- Visual Studio 2022
    - For Windows or Mac
    - A little slow for MAUI applications
    - Android Emulator takes forever to start
    - VS for Mac has depenency on XCode which seems to fail for me :-(
    - On Windows, Nuget source needs to be updated to resolve packages!!!
- Windows Specific:
    - Windows Terminal (comes bundled in Win11)
    - winget if you can

**Please note** I created a Win11 VM in Azure Cloud to experiment with developing on Windows. 