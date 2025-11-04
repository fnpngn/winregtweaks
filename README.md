Simple windows registry tweaks I use

1. [Always show extended context menu (old right click)](#win11alwaysshowextendedcontextmenu)
2. [Set custom hilight color](#sethilightcolor)
3. [Open directory inside {IDE}](#opendirectoryincontextmenuitem)
4. [Fix font drop shadows](#fix-desktop-font-drop-shadows)
5. [Disable Automatic Updates forever](#disable-windows-updates)

# Win11AlwaysShowExtendedContextMenu
Enable/Disable Windows 10 style context menu IN WINDOWS 11   
Makes it so that you don't have to show more options every time, defaulting to the old context menu.   
![](Screenshots/DefaultContextMenu.png) ![](Screenshots/ExtendedContextMenu.png)   
   
   
# SetHilightColor
Set your explorer selection and highlight color to a custom RGB value.
Default value is hot pink
Open in Notepad++ or Right Click -> Preview to modify the color
![](Screenshots/SetHilightColor.png)   

If you are using **Windows 11** and "Lock" or "Sleep" then the coloring can revert to default blue when you relog until you restart your PC again. No fix for that.
- You need to fully **restart** for changes to apply correctly
<details>
  <summary>Some color values (click to show)</summary>
  	<ul>
		<li> `80 80 80` is gray </li>
		<li> `128 0 0` is tame red </li>
		<li> `0 128 0` is tame green </li>
		<li> `0 0 128` is tame blue </li>
		<li> `0 128 128` is teal </li>
	</ul>
	I use gray
</details>   
   
   
   
# OpenDirectoryInContextMenuItem
Adds a context menu subfolder when clicking on a directory BACKGROUND (no item selected) to open the current folder inside an IDE

The template contains Visual Studio 2022, CLion and IDEA ripped from their default definitions   
![](Screenshots/OpenProjectIn.png)   
Does NOT delete already added "Open .." entries, see [How to delete/view existing entries](#how-to-delete/view-entries-that-are-already-in-the-context-menu)

### How to modify this template
Basic comments are inside the .reg file (Open in Notepad++ or Right Click -> Preview)

The first entry is the root folder (`[HKEY_CLASSES_ROOT\Directory\background\shell\Project]`) :
- **Icon** is your context menu folder icon, default value is Visual Studio
- **MUIVerb** is the folder **name**
- **SubCommands** needs to remain empty

`[HKEY_CLASSES_ROOT\Directory\background\shell\Project\shell]` just needs to exist

For every entry that follows:
- `@="Open with CLion"` is the **name** of the context menu **item**
- **Icon** is the context menu item icon
- launch command is a separate entry after that


### How to delete/view entries that are already in the context menu
- If you want to extract the values for existing "Open folder inside X" entries automatically
- If you now have the IDEs in your context menu root along with the Project folder and want to delete them

1. Type `regedit` into your start menu and open the registry editor
2. Paste `HKEY_CLASSES_ROOT\Directory\background\shell` into the address bar at the top

Everything you see under `shell` on the left are the current context menu options.   
You can **export** the entries by right clicking the ones you're interested in and selecting "Export", saving the .reg file.   
You can then copy their values and put them in a template.    
Watch the `[]` address as it must match the template for it to work (the entries should be under 'Project/shell/{YourEntryRoot}`)

- Delete the entries you don't need through the context menu. Make sure to "Export" them as backup before you make sure your context menu works correctly.

# Fix Desktop Font Drop Shadows
Irrelevant for Windows 11: it is finally fixed in Windows 11!  
  
Windows 10 has introduced a bug with the font "drop shadows" option, which caused the font shadows to enable at random (or when changing desktops / fullscreen applications) making your desktop font look ugly even when this option is disabled   
This issue can be fixed by restarting file explorer via the script.   
The option itself is located under Start Menu -> Advanced System Settings -> Performance -> Use drop shadows   
![](Screenshots/FontShadow.png)
![](Screenshots/FontShadowDisabled.png)   

![](Screenshots/DisableFontShadows.png)
   
    
# Disable Windows Updates
Disables windows updates forever instead of a fixed timeout.   
Use the _Undo file to re-enable.    
Reboot to apply.