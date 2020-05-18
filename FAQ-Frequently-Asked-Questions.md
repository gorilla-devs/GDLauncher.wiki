# Gorilla Devs Launcher (GDLauncher / GDL) - FAQ  

---  

[//]: # "Internal Link List:"
[ConsoleAndLog]: Console-and-Log
[JavaInstallers]: java-64-bit-installers

---  

## [First time using GDLauncher, click here.][JavaInstallers]  

Check the **[Console >_][ConsoleAndLog]** and compare the error to the ones listed below.  

#### Section Links:  
  - [Provide Information for us to help you better](#what-we-need-to-know-to-help-you)  
  - [GDL - View Console Log][ConsoleAndLog]  
  - [Java Installer Sources][JavaInstallers]  

---  

## What We Need To Know To Help You  

If you provide answers to these **basic** questions, 
it will make it easier for others to provide better answers to your questions / help requests sooner with less back and forth questions/answers.
  - Describe your issue as best as you can (hard right).  
  - What Operating System (**OS**) are you using?  Windows, MacOS, Linux.
  - Please provide a copy of the **Full** [GDLauncher log][ConsoleAndLog].  
  - If you are trying to use a modpack:  
    - what is the name of the pack?  
    - what version is it?  
  - If making your own mod pack:  
    - What Minecraft version?  
    - Did it work before adding a bunch of mods?  
  - If vanilla Minecraft, what version?  
  - Other Questions that might come up:  
    - Looks like nothing happened after (clicking launch / double clicked)?  
    - Did you see a minecraft window appear and have a loading bar before disappearing again?  
    - It crashed when entering a world (single player / multiplayer)?  
    - Did you get an error message in the [Console][ConsoleAndLog]?  

---  
---  

## FAQ - New GDLauncher version is out time for new FAQs....


### MacOS Issue - Auto installed java has incorrect permissions to run.
```
ps stderr: /bin/sh: /Users/me/Library/Application Support/gdlauncher_next/java/8u242-b08/bin/java: Permission denied
```

Open an terminal window and running this command (replace <YOURNAME> with your user account name) should allow GDL to run this java.  
```
chmod 755 "/Users/<YOUNAME>/Library/Application Support/gdlauncher_next/java/8u242-b08/bin/java"
```
Any instances installed (including ones auto imported from previous gdl version) before this change was made will have to be re-addded if they are a forge version higher then 1.12.2.  
The reason is after 1.12.2 MinecraftForge has to run a patch process using the java install. Which it could not do before since we needed to fix the permissions on java.
Sorry about that miss hap. We will get it fixed as soon as we can.    

If you had installed AdobtOpenJDK manually for the previous version you can use that instead as well. It will be at this path:  
```
/Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home/bin/java
```

#### Minecraft Logs
Right click on the instance you want to open the folder for, a contexual menu will appear and select **open folder**.  

From here you can easily find:  
- **logs** folder which will contain any logs minecraft makes when it runs.  
- **crash-reports** folder should contain a log file with the reason it crashed with out all the extra junk.  

---  
