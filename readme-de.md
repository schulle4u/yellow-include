# Include 1.0.1

Geteilte Seiten einbinden. Erweiterung für Yellow. Entwickelt von Steffen Schultz.

<p align="center"><img src="screenshot.png" alt="Bildschirmfoto" /></p>

## Wie man eine Erweiterung installiert

[ZIP-Datei herunterladen](https://github.com/schulle4u/yellow-include/archive/refs/heads/main.zip) und in dein `system/extensions`-Verzeichnis kopieren. [Weitere Informationen zu Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md).

## Wie man geteilte Seiten einbindet

Erstelle eine `[include]`-Abkürzung. 

Das folgende obligatorische Argument ist verfügbar:

`Name` = Name der einzubindenden Seite  

## Beispiele

Hier ist eine Beispiel-Blogseite mit Autorenprofil:

```
---
Title: Blog-Beispielseite
Published: 2020-04-07
Author: Yellow
Layout: blog
Tag: Beispiel
---
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. [--more--]

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

[include profile-yellow]
```

Hier ist eine Beispielseite `content/shared/profile-yellow.md`: 

```
---
Title: profile-yellow
---
## Über Yellow

Yellow ist für Menschen die kleine Webseiten machen. [Mehr erfahren](https://github.com/annaesvensson/yellow). 
```
