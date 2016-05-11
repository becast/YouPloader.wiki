**YouPloader fails to launch.**  

Create a backup of your %userprofile%\YouPloader folder and delete it.
Launch YouPloader and see if the error persists.
If this does not work please open an Issue and attach the logfile.html in the %userprofile%\YouPloader folder

**Updating YouPloader** 

Updating YouPloader is straight forward:

### With the installer
Just download the latest installer and execute it. It will perform the necessary steps if you have installed YouPloader with the installer previously.  
If you did not use the installer before you can just install it in your preferred location.

### Manually  
Delete the /lib folder, YouPloader.jar, youploader.sh and YouPloader.exe in the Directory you unzipped YouPloader in, unzip the new version in that Directory

**Downgrading YouPloader** 

Download/Install the version you want to go back to. *Please not that it must be a version you had installed and at least ran once previously.*  
Navigate to your %userprofile%\YouPloader\data\ directory and delete the data.db file. Rename the bak-*date*.db file, that corresponds to the date you updated, to data.db. Now your YouPloader is downgraded.