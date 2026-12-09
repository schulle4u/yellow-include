# Include 1.0.1

Include shared pages. Extension for Yellow. Developed by Steffen Schultz.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to install an extension

[Download ZIP file](https://github.com/schulle4u/yellow-include/archive/refs/heads/main.zip) and copy it into your `system/extensions` folder. [Learn more about extensions](https://github.com/annaesvensson/yellow-update).

## How to include shared pages

Create a `[include]` shortcut. 

The following mandatory argument is available:

`Name` = Name of shared page  

## Examples

Here is an example blog page with included author profile:

```
---
Title: Blog example page
Published: 2020-04-07
Author: Yellow
Layout: blog
Tag: Example
---
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. [--more--]

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

[include profile-yellow]
```

Here is an example page `content/shared/profile-yellow.md`: 

```
---
Title: profile-yellow
---
## About Yellow

Yellow is for people who make small websites. [Learn more](https://github.com/annaesvensson/yellow). 
```
