# Gorilla Devs Launcher (GDL) - FAQ  

---  
---  

#### Section Links:  
  - [Provide Information for us to help you better](#what-we-need-to-know-to-help-you)  
  - [How To Check Java Version](https://github.com/gorilla-devs/GDLauncher/wiki/Check-Java-Version)  
  - [View Console Logs](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files)  
  - [Where is GDLs log file?](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files)  
  - [GDL - Crash When Opening Settings](#crash-when-opening-settings)  
  - [Minecraft Doesn't Start Causes:](#why-does-minecraft-not-start)  
    - [Not starting no error in console](#not-starting-no-error-in-console)
    - ["Could Not Create The Java Virtual Machine"](#could-not-create-the-java-virtual-machine)  
    - ["Java Not Found"](#java-not-found)  
    - [Game does not start, No error in console](#not-starting-no-error-in-console)  
    - ~~[Modded Minecraft 1.14.4 Modpacks Will Not Start](#modded-minecraft-1144-modpack-will-not-start)~~ (only affects 0.12.3 and below.)  
    - [Any instance with forge does not launch](#any-instance-with-forge-does-not-launch)
  - [Java Installer Sources](#Java-64-bit-Installers)  
  - [GDL - Change instance folder location](#change-instance-folder-location)  
  - [GDL - Open Instance Folder / Get to minecraft logs/crash-reports](#how-to-easily-get-minecraft-log)  

---  

### What We Need To Know To Help You  

If you provide answers to these **basic** questions, 
it will make it easier for others to provide better answers to your questions / help requests sooner with less questions, less chat spam etc.
  - What Operating System (**OS**) are you using?
  - What version of GDLauncher are you using?
  - What java version do you have installed?
  - Please provide a copy of the **FULL LOG FILES** (not the part you think is wrong in them) using pastin, githubgist, or other service that allows you to upload the contents of or the files them selves.
    - See this link for log file location for [GDLauncher](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files).  
    - If the error is happening before minecraft, we need the [GDLauncher logs](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files).  
    - If it is after minecraft shows up, we need the [minecraft logs](#how-to-easily-get-minecraft-log)   from the instance folder that minecraft makes.  
  - What minecraft version are you having trouble with? Or if you are trying to use a modpack, what is the name of the pack, and what version of it?  
  - Describe how  far along minecraft got in the process of starting? Examples List:  
    - Looks like nothing happened after (clicking launch / double clicked)?  
    - Got an error message?  
    - Did you see a minecraft window appear and have a loading bar before disappearing again?  
    - It crashed when entering a world (single player / multiplayer)?  
    
Eexample(s) of this is:  

**User:** I am having trouble, the pack i am trying to play will not open.  
It is "All the mods 4" i tried version 0.1.9. I have windows 10, gdl is 0.12.3, java 1.8.0_231 I didn't see anything show up at all.  

**User:** I can't get into the settings for gdl it [crashes when i click the gear icon](#crash-when-opening-settings). Windows 10, GDL 0.13.2.  

**User:** [I see the minecraft window show up but it crashes before i get to the menu](#could-not-create-the-java-virtual-machine). Windows 10 Gdl 0.12 java 1.8.0_51. Here is the crash log minecraft made [pastebin link url] (or any other log upload service like github gist). please help idk how to read it.  

---  

### How to open and view the console in GDL:  
[How to get to the saved log files](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files). 
![Example Image](https://i.imgur.com/VUy9i7R.png)  
![Example Image](https://i.imgur.com/uV2V0rT.png)  
[How to get to the saved log files](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files).  
 
---  

### Why Does Minecraft Not Start  
#### Could Not Create The Java Virtual Machine  

**User:** I just installed GDL and minecraft does not start. how do i fix?  

**Support:** Could be a couple of things. What error messages are you getting in the console?  
[How to View Console Logs](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files)  

**User:** I have this message:  

    Error: Could not create the Java Virtual Machine.
    Error: A fatal exception has occurred. Program will exit.
    Invalid maximum heap size: -Xmx8192m <--(This number might be different for you)
    The specified size exceeds the maximum representable size.
    
    a @ console.js:72
 
 **Support:** It means you are running a 32-bit version of java which does not support Xmx above Xmx4096m of ram. Please uninstall it and download and install a 64-bit version of java. See The [Java Installer Section](#java-64-bit-installers).  
 
 ---  
 
 #### Java Not Found  
**User:** I just installed GDL and minecraft does not start. how do i fix?  

**Support:** Could be a couple of things. What error messages are you getting in the console?  
[How to View Console Logs](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files)  

**User:** Java not found.  

**Support:** GDL does not include a java version like the vanilla minecraft launcher or twitch (which uses the vanilla launcher to actually launch minecraft). It also does not install java, you will have to download and install a version of java to use. See The [Java Installer Section](#java-64-bit-installers).  

---

#### Not Starting No Error In Console

**User:** I have tried installing and running both vanilla and modpacks, none of them start. I get no errors in the console ether.  

**Support:** That sounds like a problem with the java install. I recommend you uninstall any java versions listed on your control panel(windows) and download a fresh installer of a java 8 (1.8.0_XXX) 64-bit version of java. After that make sure GDL's `GDL settings > java > Java Custom Path` is pointing to where it installed.   
**Support:** Using oracle as my example `C:\Program Files\Java\jre1.8.0_XXX\bin\java.exe` is my path to java.  
**Support:** `C:\Program Files (x86)\Common Files\Oracle\Java\javapath\java.exe` is another valid path to java but this is a file that points to the real install location.  
[Java Installer Sources](#Java-64-bit-Installers)  
[How to View Console Logs](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files)  

---  

#### Modded Minecraft 1.14.4 Modpack Will Not Start  

#### **Note:** This is about GDL 0.12.3 and below.

**User:** I can't get the modpack to start. what is wrong? Vanilla and other packs work just fine.  

**Support:** What pack is it, what version of the pack, and What java version? Also posting logs with your questions regarding errors can help alot.  
[How to View Console Logs](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files)  
[Check Your Java Version](https://github.com/gorilla-devs/GDLauncher/wiki/Check-Java-Version) (doesn't show jvm ex: openj9)  

**User:**  It's a 1.14.4 modpack. All The Mods 4 version 0.1.9 of the pack. java is adopt openJ9 1.8.0_12.  

**Support:** GDL (v0.12.3 and below) has a known bug when running the installer for forge 1.13.2 and above.  
It is caused by having a space in the path used by the installer for forge.  
This happens when your computer user account name has spaces in it.  
like this: `C:\Users\First_Name Last_Name\AppData\Roaming\GDLauncher\instances\libraries`.  
Simply changing where GDL stores these library files allows it to install. Twitch Has this same issue and moving it's stances location also fixes that.  
Please follow the [Change instance folder location](#change-instance-folder-location) instructions.  

**Also:** openJ9 does not work with forge 1.14 and above. You will have to install a different jvm(java).  
[Java Installer Sources](#Java-64-bit-Installers)  

---

#### Any instance with forge does not launch  

**User:** I can not get any of my instances with forge to work. What is wrong with GDL?  

**Support:** Could be a couple of things. What error messages are you getting in the console?  
[How to View Console Logs](https://github.com/gorilla-devs/GDLauncher/wiki/How-to-view-console-and-log-files)  

**User:** I get this:  
```
[error] Exception in thread "main"
[error] java.lang.ClassCastException: class jdk.internal.loader.ClassLoaders$AppClassLoader cannot be cast to class java.net.URLClassLoader (jdk.internal.loader.ClassLoaders$AppClassLoader and java.net.URLClassLoader are in module java.base of loader 'bootstrap')
at net.minecraft.launchwrapper.Launch.(Launch.java:34)
at net.minecraft.launchwrapper.Launch.main(Launch.java:28)
```

**Support:** This can happen when your launcher is trying to use a newer version of java that minecraftforge currently does not support. java 8 is the only version currently supported for forge.  
**Support:** If you don't have java 8 you can find installers for it here [Java Installer Sources](#Java-64-bit-Installers)  

---  

 #### Java 64-bit Installers  
 Here are a few places to find a 64-bit version of java.  
 You will need 64-bit version to use anything above 4GB of ram.  
 Modded minecraft works with java version 8 (you might see it listed as version 1.8.0_XXX). Java 8 is required by forge as some of the code in it does not exist in newer versions of java (9, 10, etc).  
 
 
 **Notes:**  
 - [Java Virtual Machine (JVM)](https://www.javaworld.com/article/3272244/what-is-the-jvm-introducing-the-java-virtual-machine.html) - It basically translates the java code into native code for your specific operation system (OS). 
 - Java has [Long Term Support (LTS)](https://en.wikipedia.org/wiki/Long-term_support) versions, and only those should be used unless your a programmer. Currently [java's LTS versions are 8, 11, 17](https://en.wikipedia.org/wiki/Java_version_history)  (planned).  


  - **Installer Sources:**  
    - For windows:  
      - AdoptOpenJDK: [OpenJDK 8 (LTS)](https://adoptopenjdk.net/). [(**Forge does not like OpenJ9 do not use it**)](https://i.imgur.com/ncn5Nno.png)  
      - Amazon's openJDK [Corretto 8](https://aws.amazon.com/corretto/).  
      - Oracle [Java 8 JRE](https://www.java.com/en/download/manual.jsp). Grab the one listed as: **Windows Offline (64-bit)**.  
      - Azul OpenJDK: [Zulu Java 8 (LTS)](https://www.azul.com/downloads/zulu-community/?&version=java-8-lts&os=&os=windows&architecture=x86-64-bit&package=jdk).  


    - Mac OSX (Get the JDK not the JRE):  
      - AdoptOpenJDK: [OpenJDK 8 (LTS)](https://adoptopenjdk.net/releases.html). [(**Forge does not like OpenJ9 do not use it**)](https://i.imgur.com/ncn5Nno.png)  
      - Amazon's openJDK: [Corretto 8](https://aws.amazon.com/corretto/).  
      - Oracle [Java 8 JDK](https://www.java.com/en/download/manual.jsp).  
      - Azul OpenJDK: [Zulu Java 8 (LTS)](https://www.azul.com/downloads/zulu-community/?&version=java-8-lts&os=&os=macos&architecture=x86-64-bit&package=jdk).  


    - Linux:  
      - AdoptOpenJDK: [OpenJDK 8 (LTS)](https://adoptopenjdk.net/releases.html). [(**Forge does not like OpenJ9 do not use it**)](https://i.imgur.com/ncn5Nno.png)  
      - Amazon's openJDK: [Corretto 8](https://aws.amazon.com/corretto/).  
      - Azul OpenJDK: [Zulu Java 8 (LTS)](https://www.azul.com/downloads/zulu-community/?&version=java-8-lts&os=&os=linux&architecture=x86-64-bit&package=jdk).  
      - Oracle [Java 8 JDK](https://www.java.com/en/download/manual.jsp).  

---  
#### Crash When Opening Settings  

**User:** GDL crashes when i try to access the settings (cog/gear icon) ![Settings Cog](https://user-images.githubusercontent.com/8376628/70577122-746a5900-1ba2-11ea-9338-ba1f46124d1d.png) and displays ![Creeper Error Page](https://i.imgur.com/7wDTRGO.png). How do i fix this?  

**Support:** This is a known bug in GDL v0.12.3 and below. It is unable to read the mojang login token and is erroring out. The fix is really easy, all you have to do is login with your minecraft account again when you first start GDL instead of using the **Login As [Your Username]** button.  
![Log in Fields](https://user-images.githubusercontent.com/8376628/70577629-987a6a00-1ba3-11ea-8daa-192a6158365c.png)  

If you need to log out this is where the button is:  
![Log Out Button](https://user-images.githubusercontent.com/8376628/71512880-fee3d580-288f-11ea-8166-d575bd0a6cec.png)  

---  

#### Change Instance Folder Location  

  - [Imgur Album](https://imgur.com/a/l63OppM)  
  - Restart GDL after chaning this path to apply changes.
.  
.  
.  
.  
.  
.  


---  

#### How To Check Java Version  

  - [All OS Instructions](https://github.com/gorilla-devs/GDLauncher/wiki/Check-Java-Version)  
    - [Windows](https://github.com/gorilla-devs/GDLauncher/wiki/Check-Java-Version#windows-check-java-version)  
    - [Mac OSX](https://github.com/gorilla-devs/GDLauncher/wiki/Check-Java-Version#macosx-check-java-version)  
    - [Linux](https://github.com/gorilla-devs/GDLauncher/wiki/Check-Java-Version#linux-check-java-version)  

---
#### How To Easily Get Minecraft Log
Right click on the instance you want to open the folder for, a contexual menu will appear and select open folder.  
![GDLauncher_Q2UQwNGk9B](https://user-images.githubusercontent.com/8376628/70662636-8f020800-1c5e-11ea-870b-5daae91b630a.png)  

From here you can easily find the **logs folder** which will contain any logs minecraft makes when it runs.
Also the **crash-reports folder** should contain a log file with the reason it crashed.

---
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
.  
 
---

Notes:  
Helpful markdown info  
[Markdown Cheat sheet](https://markdown-it.github.io/)  
[images directly in gist guide](https://gist.github.com/kannankumar/4c613cac6d9db896062a16e1cc57d3e5)  