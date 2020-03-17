### Changing The Instance Storage Location  

---  
---  

Create a new folder. The shorter the path the better, so i am going to use `D:\gdl` for mine.   
![createNewFolder](img/change-instance-folder-location/createNewFolder.png)  

Next open GDL's settings (gear icon)  
![settingsGear](img/change-instance-folder-location/settingsGear.png)  

Go to the **instances** tab.  

Change the **Override Default Instances Path** toggle switch to the on position (blue).  
A new section will appear: **Instances Custom Path**.  

Note the current location shown in the dark text area, this is where you current files are stored. We will need to move these after changin the path. 

The default path will be:  
`C:\Users\<your_username>\Appdata\Roaming\GDLauncher\instances`

`AppData` is a hidden folder on windows, in order to get to inside it you can:  
1. In **windows explorer**(any folder window), under the **view** menu, Tick the **Hidden Items** option, then you can see **AppData** inside `C:\Users\<your_username>` folder.  
2. click in the address bar top of file explorer and type in `%AppData%` then press enter. This will take you into `C:\Users\<your_username>\Appdata\Roaming`.  
3. Press the **Windows Key + R** on your keyboard. This will open the run window. Type in `%AppData%` and press **enter key** or click on the **okay**.


Change the **Instances Custom Path** to the folder you made ether by typing in the full path or clicking on the folder icon to the right.  
![settingsInstancePath](img/change-instance-folder-location/settingsInstancesCustomPath.png)  

Now close GDLauncher.  

Move the folders from:  
`C:\Users\<your_username>\Appdata\Roaming\GDLauncher\instances`  
to the new folder you made.  

If you do not move them, non of the existing instances you installed will be located as well as all the minecraft files (assets) will have to be downloaded again when you add new instances.
![moveFolders](img/change-instance-folder-location/moveFolders.png)  

You can now restart GDLauncher.  

All the instances you had should still show up and you should be able to run minecraft with out getting an error about **Command length to long**.  

---  

Steps are the same for MacOS, and linux.  

MacOS default location is:  
`/Library/Application Support/GDLauncher/Instances` ??

Linux default location is:  
`~/.config/GDLauncher/instances` ??