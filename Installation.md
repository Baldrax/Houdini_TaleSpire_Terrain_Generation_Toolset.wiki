#### These Instructions are available in a YouTube Tutorial
[<img src="https://user-images.githubusercontent.com/100365731/295204108-77d236e7-9074-46d8-a26e-5568ffa5fca2.png">](https://youtu.be/oD1RVZ7TY0M)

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

    ![image](https://user-images.githubusercontent.com/100365731/202895638-22e0e92f-b662-43fc-8377-bae28baa4d7e.png)

- In your Houdini19.x directory, usually located in `Documents\Houdini19.x` create a `packages\` directory and
inside that directory create a file called `HTTGT.json`.
  - :warning: On MacOS this directory is `~/Library/Preferences/houdini/19.x`

    ![image](https://user-images.githubusercontent.com/100365731/202895790-a59a1216-097c-4b36-9683-1ba395b91650.png)

- Copy the following code block in to the contents of the file but replace the path with the full path to where you installed the toolset, make sure it points to the `packages` directory inside the toolset path.

    ```
    {
        "package_path": "D:/Users/<username>/Documents/TaleSpire/Houdini_TaleSpire_Terrain_Generation_Toolset/packages"
    }
    ```
    :warning: **If you copy and paste the path swap the backslashes "\\" with forward slashes "/"**

- Launch Houdini and you should be able to create a `TaleSpire_Terrain` node in the `/obj` network editor.
If you can't, something went wrong, check all the steps.  
1. Mouse over the blank pane labeled Objects and hit Tab.
2. Start typing "talespire" in the search field of the TAB Menu.
3. Select the "TaleSpire Terrain" Node.
4. Place it in the Object network.

    ![image](https://user-images.githubusercontent.com/100365731/202896821-b14fdda6-39de-4ff9-bf80-ea34367f87fe.png)


- After placing the `TaleSpire_Terrain` node, go to the settings tab on that node and set the `talespire_directory` 
parameter to be the location of your TaleSpire install. This setting should persist for new scenes and nodes.
  - :warning: On MacOS this directory was here `~/Library/Application Support/Steam/steamapps/common/TaleSpire/TaleSpire.app/Contents/Resources`
    
![image](https://user-images.githubusercontent.com/100365731/202897645-a3818a27-3501-4021-9b10-bf3ee45be612.png)

- Create amazing Terrains and share your work!