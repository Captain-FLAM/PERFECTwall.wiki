Pour compiler ce programme, vous aurez besoin de :

[Visual Studio (Community)](https://visualstudio.microsoft.com/fr/) qui est gratuit.  
[.NET Framework 4.5.2 Developer Pack](https://www.microsoft.com/fr-fr/download/details.aspx?id=42637)  
OU une [version supérieure](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) ( 4.6.2 à 4.8 )

Dépdendances pour « IniParser » et « WinDivertSharp » :

Package NuGet : **NETStandard.Library (2.0)**

Ma philosophie pour stocker les paramètres d'une application :

- Concernant la sécurité, ils doivent être stockés dans la base de registre.  
- Pour les configurations, il est préférable de les mettre dans un fichier .ini (Ce qui rend aussi l'application "Portable").  
- Les langues sont également enregistrées dans des fichiers .ini, ce qui permet de traduire l'application sans toucher au code.  
(et permet ainsi à tout le monde de participer à l'internationalisation de ce magnifique projet)  
- Enfin pour les règles du pare-feu, j'ai choisi de les stocker dans un fichier SQLite 3.

