# Windows Installation
There are two options: Install with git (**RECOMMENDED** for easy updating) or installing through the .zip (**DISCOURAGED**)

## Git installation (recommended) 
1. Download [NodeJS](https://nodejs.org/en/download) and run the installer
2. Download [Python](https://www.python.org/downloads/) (**NOT 3.13**) and run the installer (**MAKE SURE TO TICK THE BOX THAT READS "Add Python to PATH"**)
3. Donwload [git](https://gitforwindows.org/) and run the installer
4. Create any folder **OUTSIDE ANY WINDOWS CONTRROLLED FOLDER** (Program Files, System32 etc.), your desktop for example is a good place, but feel free to choose other places.
5. Open the folder you just created and write in the "Address bar" at the top `cmd`, and press `Enter`
![image](https://github.com/IUrreta/DatabaseEditor/assets/95303008/e0f8b123-0557-4783-a2dd-242eb12e7718)
6. Once the black box appears (Command prompt), copy and paste this command:

`git clone https://github.com/IUrreta/DatabaseEditor.git -b release` and press
`Enter`

The Command Prompt should something like this

![image](https://github.com/IUrreta/DatabaseEditor/assets/95303008/5fa0385c-d757-4c11-b2b9-5367794f5629)

7. You should have a `Database Editor` folder inside the folder you just created, open it.
8. Click `run.bat` and the tool should open for you (Note: the .bat extension may not show up in your Winwows Explorer, in that case the file you're looking for will be named just `run`, but don't worry, it's the same)

[Video tutorial](https://www.youtube.com/watch?v=ashrVev0KFY) of how to go the git installation (3 minutes long)

## Zip installation (discouraged)
1. Download [NodeJS](https://nodejs.org/en/download) and run the installer
2. Download [Python](https://www.python.org/downloads/) and run the installer (**MAKE SURE TO TICK THE BOX THAT READS "Add Python to PATH"**
3. Go into the [Releases](https://github.com/IUrreta/DatabaseEditor/releases) tab and select `Source code(.zip)` from the **LATEST** release
4. Extract the `.zip` using `WinRar` or `7-zip`
5. Go into the `Database Editor-x.x.x` folder and click `run.bat` (Note: the x.x.x will indicate the version you have downloaded)

[Video guide](https://www.youtube.com/watch?v=5BjV3vFMxd4)

# Linux/MacOS Installation
For this isntallation, everything will be done ina  Terminal (Command box), and Python will be needed

1. Download NodeJS, git and python (the method for this will vary depending on your system, python should be installed by default on MacOS)
2. Copy and paste this command in the Command Box: `git clone https://github.com/IUrreta/DatabaseEditor.git -b release` and press `Enter`
3. Execute the `launch.sh` (Note: If the file doesn't have executiion permissions run this command before: `chmod +x launch.sh) with `./launch.sh`


# Set-up

Once you have installed with any of the methods, you will have to copy adn paste your Save Files into the `Database Editor` folder, in order for the tool to detect them. Your saves will be located in: `C:\Users\XXX\AppData\Local\F1Manager23\Saved\SaveGames` where `XXX` is your username. If the `AppData` folder does not appear go to `View > Show` in the `Windows Explorer` and then click on `Hidden elements`.

⚠️⚠️⚠️**MAKE SURE TO DO A BACKUP OF YOUR SAVE FILE BEFORE EDITING. THE TOOL WILL AUTOMATICALLY DO ONE (located in the `backup` folder) JUST IN CASE BUT I CAN NOT ASSURE YOU THAT THIS BACKUP WILL BE IN A FUNCTIONAL STATE**⚠️⚠️⚠️

Once you are done editing your save, **YOU HAVE TO PASTE BACK YOUR SAVES INTO THE SaveGames FOLDER YOU COPIED THEM FROM**, if not, your changes will not be seen in game.
