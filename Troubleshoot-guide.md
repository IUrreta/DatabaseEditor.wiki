# Could not connect with backend
If you are getting the `Could not connect with backend` error like in the screenshot below, then it's very likely that during the python installation something went wrong. This doesn't mean necessarily that you did something wrong, but fortunately for you it's an easy fix.

![image](https://github.com/IUrreta/DatabaseEditor/assets/95303008/c081f6cd-9674-4b92-8d9b-1a2dc369f552)

### Reinstalling Python ###

First of all, I would recommend to uninstall any version of Python you have installed and downlaod the LATEST one from here: https://www.python.org/downloads/

Now, when opening the installer you HAVE TO MAKE SURE TO **CHECK THE BOX THAT SAYS "Add Python.exe to PATH" AND SELECT THE INSTALLATION THAT READS BELOW "Includes IDLE, pip and documentation"** (both marked in red in the screenshots below)


![python1](https://github.com/IUrreta/DatabaseEditor/assets/95303008/db8eb3eb-c152-4720-a681-e5d84648fc0a)

Then try to run the tool again when the installation is completed. If the issue persists, double click on the file named launch.bat.

If you get an error that reads something like:
 
`'py' is not recognized as an internal or external command`

Then probably something went wrong during the installation again. You can try opening the `launch.bat` in any text  editor and change every `py`for a `python`

Then try to run again, af if it doesn't work, try to run again with the launch.bat.

If the error read something like:

`'python' is not recognized as an internal or external command`

Then try to search for a guide to add python to PATH enviormental variables.

However, it is very strange that if you installed python selecting the two options that were marked in red in the screenshot you still got any of the previous 2 errors.

### Installing pip manually ###

If, on the other hand (which is still very strange if you selected both options marked in red) you get a similar error to this:

`'pip' is not recognized as an internal or external command,`

`operable program or batch file.`

`Traceback (most recent call last):`

`File "C:\Users\XXX\AppData\Local\F1Manager23\Saved\SaveGames\DatabaseEditor-release\back\[back.py](https://back.py/)", line 2, in <module>`

`import websockets`

`ModuleNotFoundError: No module named 'websockets'`

This means that your system doesn't recognize the `pip` command. `pip` is a tool necessary for installing a library that doesn't come installed by default with Python. We'll try to manually install `pip now`.
 
Open a command prompt. This can be done typing in the `Search bar` windows `cmd`.

Now paste and enter the following command:

`python --version`

You should get an ouput similar to 

`Python 3.11.4` (This depends on what version you have installed, don't worry if the numbers change a bit)

If you didn't get this output and you got something similar to:

`'python' is not recognized as an internal or external command`

Then my only advice is to reinstall Python and triple check that you follow my instructions on the installer that I mentioned earlier.

If you got the expected output, then, paste and run the following command:

`curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py`

And finally paste and run this command:

`python get-pip.py`

This should have installed `pip` and you now should be able to run the tool with no issues. Enjoy!
