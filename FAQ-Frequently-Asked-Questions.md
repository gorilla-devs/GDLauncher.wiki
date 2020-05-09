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
  - [How To Check Your Java Version](Check-Java-Version)  
  - [GDL - View Console Log][ConsoleAndLog]  
  - [GDL - Log file location][ConsoleAndLog]  
  - [GDL - Crash When Opening Settings](#crash-when-opening-settings)  
  - [Issues Starting Minecraft - List Of Errors:](#issues-starting-minecraft)  
    - [Not starting no error in console](#not-starting-no-error-in-console)
    - ["Could Not Create The Java Virtual Machine"](#could-not-create-the-java-virtual-machine)  
    - ["Java Not Found"](#java-not-found)  
    - [Game does not start, No error in console](#not-starting-no-error-in-console)  
    - ~~[Modded Minecraft 1.13.2+ Modpacks Will Not Start](#modded-minecraft-1144-modpack-will-not-start)~~ (only affects 0.12.3 and below.) (TwitchApp fails because of the same error.)  
    - [Any instance with forge does not launch - [error] Exception in thread "main"](#any-instance-with-forge-does-not-launch)  
    - [The command line is too long](#the-command-line-is-too-long)  
  - [Java Installer Sources][JavaInstallers]  
  - [GDL - Change instance folder location](Change-Instance-Folder-Location)  
  - [GDL - Open Instance Folder / Get to minecraft logs/crash-reports](#minecraft-logs)  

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

## Issues Starting Minecraft  

**User:** I just installed GDLauncher. I cannot get any minecraft instance(vanilla/mod pack) to start. I have tried double clicking and right click menu > select launch. A small triangle shows on the instance icon for a second then disappears and nothing else happens.

**Support:** Could be a couple of things. What error messages are you getting in the console after trying to start an instance? Should be the last one in red text.  

Not having the correct Java version installed is the most common problem. 

[Show GDLauncher Console][ConsoleAndLog]  

**User:** I have this message:  

---  

#### Could Not Create The Java Virtual Machine

```
Error: Could not create the Java Virtual Machine.
Error: A fatal exception has occurred. Program will exit.
Invalid maximum heap size: -Xmx8192m <--(This number might be different for you)
The specified size exceeds the maximum representable size.

a @ console.js:72
```
 
**Support:** It means you are running a 32-bit version of java which does not support Xmx above Xmx4096m of ram. Please uninstall it and download and install a 64-bit version of java. See The [Java Installer Section][JavaInstallers].  
**Support:** Then after that [Change The Java Path](settings-custom-java-path) in GDLaunchers Settings.  

 ---  

#### Could not find java path

```
20:44:43.395 › Could not find java path: Command failed: where java
INFO: Could not find files for the given pattern(s).

console.js:72 20:44:43.422 › Parsing json version for libraries
console.js:72 20:44:43.444 › "null" -Dfml.ignorePatchDiscrepancies=true -Dfml.ignoreInvalidMinecraftCertificates=true -XX:HeapDumpPath=MojangTricksIntelDriversForPerformance_javaw.exe_minecraft.exe.heapdump -Xms256m -Xmx4096m
--- MORE LINES OF TEXT WOULD BE HERE ---
```

**Support:** Java is not installed. You will need to install it.  
**Support:** get the installer from the list of [Java Installers][JavaInstallers]  
**Support:** Then after that [Change The Java Path](settings-custom-java-path) in GDLaunchers Settings.  

 ---  
 
 #### Java Not Found  

**User:** Java not found.  

**Support:** GDL does not include a java version like the vanilla minecraft launcher or twitch (which uses the vanilla launcher to actually launch minecraft). It also does not install java, you will have to download and install a version of java to use. See The [Java Installer Section][JavaInstallers].  

---  

#### Not Starting No Error In Console  

**User:** I have tried installing and running both vanilla and modpacks, none of them start. I get no errors in the console ether.  

**Support:** That sounds like a problem with the java install. I recommend you uninstall any java versions listed on your control panel(windows) and download a fresh [installer of a java 8][JavaInstallers] (1.8.0_XXX) 64-bit version of java. After that make sure GDL's `GDL settings > java > Java Custom Path` is pointing to where it installed.   
**Support:** Then after that [Change The Java Path](settings-custom-java-path) in GDLaunchers Settings.  
[Java Installer Sources][JavaInstallers]  
[How to View The Console][ConsoleAndLog]  

---  

#### Modded Minecraft 1.14.4 Modpack Will Not Start  

**Note:** This is about GDL 0.12.3 and below.  
You can fix TwitchApp from failing by following these steps.
<br>  

**User:** I can't get the modpack to start. what is wrong? Vanilla and other packs work just fine.  

**Support:** What pack is it, what version of the pack? Also posting the log with your questions regarding errors can help alot.  
[How to View The Console][ConsoleAndLog]   

**User:**  It's a 1.14.4 modpack. All The Mods 4 version 0.1.9 of the pack. java is adopt 1.8.0_242.  

**Support:** GDL (v0.12.3 and below) has a known bug when running the installer for forge 1.13.2 and above.  
It is caused by having a space in the path used by the installer for forge.  
This happens when your computer user account name has spaces in it.  
like this: `C:\Users\First_Name Last_Name\AppData\Roaming\GDLauncher\instances\libraries`.  
Simply changing where GDL stores these library files allows it to install. Twitch Has this same issue and moving it's stances location also fixes that.  
Please follow the [Change instance folder location](change-instance-folder-location) instructions.  

**Note:** Eclipse OpenJ9 JVM does not work with forge 1.14 and above. You will have to install a different JVM.  
[Java Installer Sources][JavaInstallers]  

---  

#### Any instance with forge does not launch  

**User:** I can not get any of my instances with forge to work. Vanilla works just fine. what is up with that?  

**Support:** Could be a couple of things. What error messages are you getting in the console?  
[How to View The Console][ConsoleAndLog]  

### Java 13  
### Java 12

**User:** I get this:  
```
[error] Exception in thread "main"
[error] java.lang.ClassCastException: class jdk.internal.loader.ClassLoaders$AppClassLoader cannot be cast to class java.net.URLClassLoader (jdk.internal.loader.ClassLoaders$AppClassLoader and java.net.URLClassLoader are in module java.base of loader 'bootstrap')
at net.minecraft.launchwrapper.Launch.(Launch.java:34)
at net.minecraft.launchwrapper.Launch.main(Launch.java:28)
```

**Support:** This can happen when your launcher is trying to use a newer version of java that minecraftforge currently does not support. java 8 is the only version currently supported for forge.  
**Support:** If you don't have java 8 you can find installers for it here [Java Installer Sources][JavaInstallers]  
**Support:** Now we need to tell GDLauncher to use this specific version so it does not try to use the wrong one. Go into GDLs settings > **java** tab > **disable autodetect java path** > a new section will show up just below called **Java Custom Path**. Click the blue folder icon to the right of it. Navigate to the folder containing your java install. The executable will be named on windows **java.exe**, MacOS and linux it will be **java**.  

---  

#### The command line is too long  

**User:** Some 1.12.2 - 1.15.2+ mod packs do not start. What is up with that?

**Support:** Is there an error message in the console?  
[How to View The Console][ConsoleAndLog]  

**User:** I get this red text in the console:  
`The command line is too long`  

**Support:** The reason for a long command is Minecraft has library files that need to be added to soimething called a classpath (minecraft forge adds more) in one big long command.  
That means the length of the start up command is longer then what nodejs/electron (what GDL is made with) supports at the moment.  

The current work around is to shorten the paths by moving the instances folder to directory closer to the drive letter.  
Example default:  
`C:\Users\LONG USER NAME\AppData\Roaming\GDLauncher\instances\etc...`  
Shorter:  
`C:\GDLauncher\instances\etc...`  

Here is how to do that and keep your current instances.  
[Change instance folder location](#change-instance-folder-location)  

---  

#### Crash When Opening Settings  

**User:** GDL crashes when i try to access the settings (cog/gear icon) ![Settings Cog](img/faq-frequently-asked-questions/gearCog.png) and displays ![Creeper Error Page](img/faq-frequently-asked-questions/gdlCrashCeeper.png). How do i fix this?  

**Support:** This is a known bug in GDL. It is unable to read the mojang login token and is erroring out. The fix is really easy, all you have to do is login with your minecraft account again when you first start GDL instead of using the **Login As [Your Username]** button.  
![Login Fields](img/faq-frequently-asked-questions/loginCredsDontAsUser.png)  

If GDL is auto logging you in, you can logout here: 
![Log Out Button](img/faq-frequently-asked-questions/logoutButtonLocation.png)  

---  

#### Minecraft Logs
Right click on the instance you want to open the folder for, a contexual menu will appear and select **open folder**.  
![GDLauncher_Q2UQwNGk9B](img/faq-frequently-asked-questions/instanceOpenFolder.png)  

From here you can easily find:  
- **logs** folder which will contain any logs minecraft makes when it runs.  
- **crash-reports** folder should contain a log file with the reason it crashed with out all the extra junk.  

---  
