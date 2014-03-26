* [Getting started](https://github.com/Proxmark/proxmark3/wiki/Windows#getting-started)
* [Requirements](https://github.com/Proxmark/proxmark3/wiki/Windows#requirements)
* [Development environment installation](https://github.com/Proxmark/proxmark3/wiki/Windows#development-environment-installation)
* [PROXMARK DRIVER INSTALLATION](https://github.com/Proxmark/proxmark3/wiki/Windows#proxmark-driver-installation)
* [UPDATE PROXMARK TO THE NEW CDC Serial INTERFACE](https://github.com/Proxmark/proxmark3/wiki/Windows#update-proxmark-to-the-new-cdc-serial-interface)
* [Testing the proxmark](https://github.com/Proxmark/proxmark3/wiki/Windows#testing-the-proxmark)
* [Notes](https://github.com/Proxmark/proxmark3/wiki/Windows#notes)
* Next steps

###Getting started
It is assumed that the reader of this document is the local administrator of a machine running Windows 7 (anyway proxmark3 can be also used under XP, Vista and Windows 8). This document is intended as a guide only. Group policies and custom configurations are outside the scope of this document. This guide has not been tested against the "Home" or "Starter" editions of Windows 7.

###Requirements
* A computer running Windows 7 with an available USB port.
* An [USB Mini-B cable](http://img.misco.eu/resources/images/products/106/CTG/81/81580//81580_1600x1600.jpg).
* A [Proxmark 3](http://proxmark.org/images/proxmark/proxmark3.jpg).
* HF and / or LF antenna for the Proxmark.
* A technical understanding of the Proxmark III is not required for the  **installation process.

###Development environment installation
1. Download (and install) 7-ZIP from here: [http://www.7-zip.org/download.html](http://www.7-zip.org/download.html)
2. Download (and install) GitHub for Windows from here: [http://windows.github.com/](http://windows.github.com/)
3. Download "ProxSpace-20100226-r390.7z" from: [http://code.google.com/p/proxmark3/downloads/list](http://code.google.com/p/proxmark3/downloads/list)
4. "ProxSpace-20100226-r390.7z" should be extracted wherever you want to keep the Proxmark project. Additionally, the location should not include spaces. For instance - "C:\Projects\Proxmark" would be acceptable whereas "C:\Users\Administrator\My Projects\Proxmark" would not.
5. Assuming you installed 7-ZIP using all of the default options, you should have 7-ZIP context menu items.
6. Right-click "ProxSpace-20100226-r390.7z" and select 7-Zip > Extract Here.
7. Assuming you installed GitHub for Windows using all of the default options, you should open it and drag&drop https://github.com/Proxmark/proxmark3 link into "drag a repository here to add" button.
8. Click on the right arrow next to "Proxmark/proxmark3" name and let it sync with the repository; source code will be downloaded here: "C:\Users\*USERNAME*\Documents\GitHub\proxmark3".
9. Rename the "C:\Users\*USERNAME*\Documents\GitHub\proxmark3" folder to "C:\Users\*USERNAME*\Documents\GitHub\pm3" and copy/ it in the \ProxSpace folder overwriting the existing one.
10. In the ProxSpace folder there should be a file called "runme.bat". Open this file with a suitable text editor. (N++ is recommended)
    1. You will need to modify the variable "MYPATH".    
 EXAMPLE:    
if your ProxSpace folder path is "C:\ProxMark\ProxSpace" you would need to change the "MYPATH" variable to "set MYPATH=%~d0\ProxMark\ProxSpace"
    2. The last line of the batch file might have a forward slash - "msys/msys.bat". You will need to change this to "msys\msys.bat".
    3. Save and close the file.
11. Test the configuration by running "runme.bat". You should see a Minimalist GNU terminal window.
12. Type "exit" to close the window.

###PROXMARK DRIVER INSTALLATION
1. Download the Proxmark drivers ("ProxSpace-Driver-Current.7z") from here: [http://code.google.com/p/proxmark3/downloads/list](http://code.google.com/p/proxmark3/downloads/list)    
[**NOTE**: if your proxmark has a firmware greater than r654 (old google code naming) you will need the new CDC serial drivers contained in **pm3-bin-756 (cdc+lua).rar** that is also available in the above link - more info in [this paragraph](https://github.com/Proxmark/proxmark3/wiki/Windows#update-proxmark-to-the-new-cdc-serial-interface)]
2. Assuming you installed 7-ZIP using all of the default options (Development Environment Installation Step 1.), you should have 7-ZIP context menu items.
3. Right-click "ProxMark-Driver.7z" and select 7-Zip > Extract Here.
4. Attach the Proxmark to the computer. A notification in the tray should appear indicating the ProxMark has been detected:
![installing device driver software](http://proxmark3.googlecode.com/svn/wiki/Windows-Installingdevicedriversoftware.jpg)

5. Open the Device Manager:    
` Start > Control Panel > System > Hardware > Device Manager ` - or -
`Win + Pause / Break > Hardware > Device Manager`.
    1. Expand out the "Human Interface Devices" and double-click the last "USB Input Device" in the tree.
    2. In the window that appears, verify the device selected is the Proxmark by checking the "Bus reported device description" value under the "Details" tab.
If the "Bus reported device description" value does not contain "ProxMark-3 RFID Instrument", close the window and try another "USB Input Device" in the tree.
    3. Click Driver > Update Driver... > Browse my computer for driver software > Let me pick from a list of device drivers on my computer > Have Disk... > Browse.
    4. In the Locate File window, navigate to the Proxmark Driver folder created at step 3. Select "ProxMark-3_RFID_Instrument.inf" then click Open > Ok > Next > Close.
        1. Installing this driver may require a restart.
        2. If you go back in to the Device Manager you should see "ProxMark-3 RFID Instrument" under the "LibUSB-Win32 Devices" node.

### UPDATE PROXMARK TO THE NEW CDC Serial INTERFACE

### Testing the Proxmark
You are now at the stage where you should be able to communicate with your Proxmark.

Go in to your Proxmark project folder and run the "runme.bat" file.
If for whatever reason "runme.bat" does not open a Minimalist GNU terminal window, open a command prompt and run "runme.bat" from there. By doing so you should see any errors and diagnose the problem.
Run the Proxmark software - "./client/proxmark3.exe".
You should see something like this:
Connected units:
1. SN: ChangeMe [bus-0/\\.\libusb0-0001--0x9ac4-0x4b8f]
proxmark3>
Next, check what firmware you are running - "hw version".
You should see something like this:
#db# Prox/RFID mark3 RFID instrument
#db# bootrom: svn 486-suspect 2011-07-18 12:48:52
#db# os: svn 486-suspect 2011-07-18 12:48:57
#db# FPGA image built on 2009/12/ 8 at 8: 3:54
Connect your antenna(s) to the Proxmark and type in "hw tune".
You should see something like this:
#db# Measuring antenna characteristics, please wait.
# LF antenna: 33.17 V @ 125.00 kHz
# LF antenna: 41.89 V @ 134.00 kHz
# LF optimal: 41.76 V @ 127.66 kHz
# HF antenna: 7.28 V @ 13.56 MHz
Type "quit" to exit out of the program.

### Notes
There are many commands available within the Proxmark client. Type "help" to list the commands available to you. You get a list of following subcommands by typing in the command you're interested followed by help (Eg. "hf help"). For detailed help please read the Proxmark User Manual.    

There is also the -h parameter you can use to see which client commands are available with or without a connected proxmark; USAGE: proxmark -h

Command shortcutting is permitted. For instance typing "hf mf re" will achieve the same results as typing "hf mf restore1k" because it is the only "hf mf" command available that begins with "re".

You might have noticed when you executed the command "hw version" there was a "-unclean" or "-suspect" in the "bootrom" or "os" version information. This information indicates that the code may have changes in the local code versus the subversion revision.

A clean build is a build that has no local changes versus the subversion revision.
Unclean builds have local changes versus the subversion revision.
Suspect builds cannot be compared against the subversion revision.
Next steps
From here on in the rest is up to you. You might want to confirm that the firmware you're running is the latest. In addition to this you might want to begin reading through the Proxmark source code and making changes of your own.

We suggest you read the following documentation:

Proxmark source and firmware upgrading
Proxmark User Manual
Antenna Construction Guide