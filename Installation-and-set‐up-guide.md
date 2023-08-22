

# Windows Installation
From 1.5.0, the Database Editor no longer needs python to be up and running! Meaning you will noly need [NodeJS](https://nodejs.org/en/download) to run the Database Editor. 

## Git installation (recommended) 
1. Downlload [NodeJS](https://nodejs.org/en/download) and run the installer
2. Donwload [git](https://gitforwindows.org/) and run the installer
3. Create any folder **OUTSIDE ANY WINDOWS CONTRROLLED FOLDER** (Program Files, System32 etc.), your desktop for example is a good place, but feel free to choose other places.
4. Open the folder you just created and write in the "Address bar" at the top `cmd`, and press `Enter`
![image](https://github.com/IUrreta/DatabaseEditor/assets/95303008/e0f8b123-0557-4783-a2dd-242eb12e7718)
5. Once the black box appears (Command prompt), copy and paste this command: `git clone https://github.com/IUrreta/DatabaseEditor.git -b release` and press
`Enter`

The Command Prompt should something like this

![image](https://github.com/IUrreta/DatabaseEditor/assets/95303008/5fa0385c-d757-4c11-b2b9-5367794f5629)

6. You should have a `Database Editor` folder inside the folder you just created, open it.
7. Click `run.vbs` and the tool should open for you (Note: the .vbs extension may not show up in your Winwows Explorer, in that case the file you're looking for will be named just `run`, but don't worry, it's the same)

[Video tutorial](https://www.youtube.com/watch?v=1N9s4pPegfk) of how to go the git installation (3 minutes long)

## Zip installation (discouraged)
1. Downlload [NodeJS](https://nodejs.org/en/download) and run the installer
2. Go into the [Releases](https://github.com/IUrreta/DatabaseEditor/releases) tab and select `Source code(.zip)` from the **LATEST** release
3. Extract the `.zip` using `WinRar` or `7-zip`
4. Go into the `Database Editor-x.x.x` folder and click `run.vbs` (Note: the x.x.x will indicate the version you have downloaded)

# Linux/MacOS Installation
For this isntallation, everything will be done ina  Terminal (Command box), and Python will be needed

1. Download NodeJS, git and python (the method for this will vary depending on your system, python should be installed by default on MacOS)
2. Copy and paste this command in the Command Box: `git clone https://github.com/IUrreta/DatabaseEditor.git -b release` and press `Enter`
3. Execute the `launch.sh` (Note: If the file doesn't have executiion permissions run this command before: `chmod +x launch.sh) with `./launch.sh`


# Set-up

Once you have installed with any of the methods, you will have to copy adn paste your Save Files into the `Database Editor` folder, in order for the tool to detect them. Your saves will be located in: `C:\Users\XXX\AppData\Local\F1Manager23\Saved\SaveGames` where `XXX` is your username. If the `AppData` folder does not appear go to `View > Show` in the `Windows Explorer` and then click on `Hidden elements`.

⚠️⚠️⚠️**MAKE SURE TO DO A BACKUP OF YOUR SAVE FILE BEFORE EDITING. THE TOOL WILL AUTOMATICALLY DO ONE (located in the `backup` folder) JUST IN CASE BUT I CAN NOT ASSURE YOU THAT THIS BACKUP WILL BE IN A FUNCTIONAL STATE**⚠️⚠️⚠️

Once you are done editing your save, **YOU HAVE TO PASTE BACK YOUR SAVES INTO THE SaveGames FOLDER YOU COPIED THEM FROM**, if not, your changes will not be seen in game.
