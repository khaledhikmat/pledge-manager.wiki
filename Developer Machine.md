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
    - VS for Mac has depenency on XCode which seems to fail until I added Xamarin for IOS!!!
    - On Windows, Nuget source needs to be updated to resolve packages!!!
- Windows Specific:
    - Windows Terminal (comes bundled in Win11)
    - winget if you can

**Please note** my main development machine is MacOS. But I created a Win11 VM in Azure Cloud to experiment with developing on Windows. 

Running in Visual Studio for Mac (7.4 preview) seems to be slow and buggy! I think it is just easier to create a MAUI solution using Visual studio but then switch to use VS Code. Once the application is developed, switch to Visual Studio for other stuff if needed. 

On MacOS, you can issue the following CLI command (from the project folder) to [test locally](https://docs.microsoft.com/en-us/dotnet/maui/ios/cli):

- Test Mac Catalyst:
```
dotnet build -t:Run -f net6.0-maccatalyst
```

- Test Mac iOS:
```
dotnet build -t:Run -f net6.0-ios
```
