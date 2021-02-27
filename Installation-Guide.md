# Installation Guide

To use mod GDevelop game wih GDMod, two steps are required:  
1. Patch the game with one of GDmods loaders
2. Load the mod into the game

The instructions depend on the loader you are using (web game or a local game). 

## Web Games

For web games you need the patcher extension (web loader). It will automatically patch games for you when loading the page, and you can then click its icon to open the control pannel, from which you can control the game and load mods.

#### Install it:
For Firefox, install it from [the extension gallery](https://addons.mozilla.org/en-US/firefox/addon/gdmod/).  
For Edge install it from [the edge extension store](https://microsoftedge.microsoft.com/addons/detail/gdmod-patcher/fobiicfnnmcnppmanflcijpcfahkfkbp).  
For Chrome, sadly, it costs money to publish an extension, which I don't currently have. You will have to download it in developper mode. To do so, go to [the realeases tab](https://github.com/arthuro555/gdmod/releases), and download the latest zip of the GDMod Patcher Extension. Unzip it to a known directory. Then, go to the chrome extension manager by typing in a new tab chrome://extensions. Make sure to enable developer mode in the top left. Then click install unpacked extension, and select the directory where you extracted the extension files. The extension should appear in the list of extensions.

#### Usage:
First, go to a page with a game. You need to click the extension to open the popup. It will check if the page has a GDevelop game:  

*Here, There is no game, so you cannot open the control pannel*
![Here, no game: impossible to open the control pannel.](https://i.imgur.com/C631xyu.png)  
*Here there is a game, so you can open the control pannel.*
![Here there is a game, so you can open the control pannel.](https://i.imgur.com/Td055KS.png)  

Click on the button to open the control pannel. You now have a control pannel linked to the game.

Now to load a mod, simply go to the mod manager tab, select load a mod, and select a mod file.
![Mod loader](https://i.imgur.com/Gyl9T0a.png)
After a few seconds it should be loaded.

## PC Games

### Installation
The base patcher (local loader) is currently available in the form of a node based CLI. To use it you will therefore require [node](https://nodejs.org/en/download/) (latest LTS version recommended).
To install the cli, only this simple command is needed:  
`npm i -g gdmod`  

### Usage

#### Patching games:
In most cases, you will want to patch an electron game, as it is the default export platform for PC in Gdevelop.
To do so, it's pretty simple. First, locate the executable o the game (the .exe file). Once you have found it, find the resources folder in the same directory. Inside it, there should be an app.asar file. Copy the path to the file and paste it into this:  
`gdmod-cli install-loader-asar "path/to/app.asar"`  
Let's say I have this game for example:  
![Example directory](https://i.imgur.com/VyIh4jX.png)  
Then this would be the path:  
![Example directory 2](https://i.imgur.com/nO0PwiP.png)  
So I would type in:  
`gdmodcli install-loader-asar "D:\\Downloads\\game-windows (4)\\resources\\app.asar"`  

This will install the mod loader into your game. Start your game once to initialize it. There sould now be a mods folder next to your app.asar:  
![Example directory 3](https://i.imgur.com/3d8tOw8.png)  


#### Installing mods:
Installing mods is as easy as it can get! You only need to drop the zip file of the mods into the mods folder next to your app.asar.