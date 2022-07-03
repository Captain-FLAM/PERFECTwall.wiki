To compile this program, you will need :

[Visual Studio (Community)](https://visualstudio.microsoft.com/en/) which is free.  
[.NET Framework 4.5.2 Developer Pack](https://www.microsoft.com/en-us/download/details.aspx?id=42637)  
OR a [higher version](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) ( 4.6.2 to 4.8 )

Dependencies for « IniParser » and « WinDivertSharp » :

Package NuGet : **NETStandard.Library (2.0)**

My philosophy for storing application settings :

- Regarding security, they must be stored in the registry.  
- For the configurations, it is better to put them in an .ini file (which also makes the application "Portable").  
- The languages are also saved in .ini files, which makes it possible to translate the application without touching the code.  
(and thus allows everyone to participate in the internationalization of this magnificent project)  
- Finally for the firewall rules, I chose to store them in a SQLite 3.

