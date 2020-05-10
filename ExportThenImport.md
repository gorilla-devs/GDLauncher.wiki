## Upgrade Guide for 0.12.4 -> 1.X.X  

There are a couple different ways to transfer the old style instances into the new.  

1. export everything in your instances and import them.  (Easiest)
2. Best results are with installing the modpack fresh and copying over the saves and settings.  (Mild)
3. Creating a new instance with forge and moving everything over.  (Mild)(Don't have to redownload the mods)

This guild is going to walk you through doing #1.  

---  

<br />

First things first.  

## !! BACKUP YOUR SAVES !!  

How do i back them up?   
Something like this:  
1. Open GDL (0.12.4).  
2. Right click on an instance.  
3. Select export 
5. Select a place to save the export. Desktop should be good for now. 
6. Check the boxes for everything you can except logs and crashreports folders.

---  

## prep before switching to the new version of GDLauncher  

1. Go into GDLs settings.  
2. Instances tab.  
3. !! Did you backup your saves and options.txt yet? / Export your instances? go do it now !!
4. Click on the "clear" button, this will delete all GDLs instances and other minecraft files it downloaded.  
5. Close GDL.  
6. Uninstall GDL.  

---   

## Install  

1. Download the new version.  
2. Run the installer.  
3. Open GDL.  
4. It will now ask you if you would like to select a existing java install or let it downloda the latest AdoptOpenJDK 8 64-bit JRE for you.  That is up to you to decide (if you know where your java 8 64-bit install is, else just let it do this for you).  
5. Login using your Minecraft Account. If you for some reason do not trust GDLauncher with your username(email) and password (why are you even using it? ), login to the vanilla launcher first. Restart GDL and it will grab the token the vanilla launcher made and use that instead.  
6. Done. Your now ready to install your instances and start playing Minecraft again.  

<br />
<br />
<br />

---  

## Re-Installing Modpack instances  

1. Bottom left of the new GDL UI click the "+" icon button and click "Import Instance".  
2. click browse and select the exported modpack zip file you made above during backup.
3. Name the instance or click the next arrow to except the default.
4. It will now install the modpack.  
5. repeat 1-4 for all the modpacks.
6. Done.  