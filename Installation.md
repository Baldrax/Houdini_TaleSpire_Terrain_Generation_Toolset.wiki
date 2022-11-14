** This page is a work in progress **
# Toolset Installation

## Houdini
- Download the latest version of Houdini here: https://www.sidefx.com/download/
  - You will have to create or log in to an account
  - Use the "Launcher" option for ease of use.
- Run the Houdini Installer.
  - For the Preferences make sure the options are checked;
    - "Automatically Install License Server"
    - "Automatically install SideFX Labs"
- Launch Houdini, so it creates the proper working folders then close it.

## Toolset 
- Download the latest release of this tool here: https://github.com/Baldrax/Houdini_TaleSpire_Terrain_Generation_Toolset/releases You will likely want the "Source Code (zip)" option for Windows.
- Unzip the file and put the directory wherever you want, I like to remove the version info and put it in
`Documents\TaleSpire\Houdini_TaleSpire_Terrain_Generation_Toolset`

![image](https://user-images.githubusercontent.com/100365731/201616837-50f34c5b-1204-4390-bb22-8b54c6713a6e.png)

- In your Houdini19.x directory, usually located in `Documents\Houdini19.0` create a `packages\` directory and
inside that directory create a file called `HTTGT.json`. Copy the following code block in to the contents of the file
but replace the path with where you installed the toolset, make sure it points to the `packages` directory:
`..\Documents\Houdini19.0\packages\HTTGT.json`
```
{
    "package_path": "D:/Users/<username>/Documents/TaleSpire/Houdini_Terrain_Generation_Toolset/packages"
}
```
:warning: **If you copy and paste the path swap the backslashes "\\" with forward slashes "/"**
- Launch Houdini and you should be able to create a `TaleSpire_Terrain` node in the `/obj` network editor.
If you can't, something went wrong, check all the steps.
- After placing the `TaleSpire_Terrain` node, go to the settings tab on that node and set the `talespire_directory`
parameter to be the location of your TaleSpire install. This setting should persist for new scenes and nodes.
- Create amazing Terrains and share your work!