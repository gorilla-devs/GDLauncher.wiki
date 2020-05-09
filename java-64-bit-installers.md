## Java 64-bit Installers  

---  

[//]: # "Internal Link List below:"

[AdoptOpenJDK]: https://adoptopenjdk.net/

[CustomPath#windows]: settings-custom-java-path#windows
[CustomPath#macos]: settings-custom-java-path#macos
[CustomPath#linux]: settings-custom-java-path#linux

[ConsoleAndLog]: Console-and-Log
[FAQ]: FAQ-Frequently-Asked-Questions

---  

## **AdoptOpenJDK**  

Go to this link: ["https://adoptopenjdk.net/"][AdoptOpenJDK].  
**OpenJDK 8 (LTS)** and **Hotspot** should already be selected for you on the web page (if not select them).  
Click on the big blue button to start your download.  

![Adopt Web Page](img/java-64-bit-installers/adoptopenjdk.net.png)  


`<version>` and `<jdk|jre>` are place holders for real values in the example paths.   
You must replace these if you copy paste the examples below to make them work.  

---  

Jump to the instructions and skip unnecessary detailed explanations:  
- [Windows](#Windows)  
- [MacOS](#macos)  
- [Linux](#linux)  

---  

### **Why Do I Need To Install Java**

Q:  
Why do i need to install **Java**? **TwitchApp** and **Vanilla launcher** work fine without it. What makes **GDLauncher** so different?  

A:  
1. **TwitchApp*** uses the **Vanilla launcher** to run and download minecraft and only manages the mods.  
2. **Vanilla launcher** downloads its own Java version(out dated) to use for you inside the .**Minecraft** folder.  
3. **GDLauncher** does not do ether of these things. That is why you need to manually download **Java 8** in order for it to work. This was done to allow users to pick and update java as wanted/needed.

---  

### **Why Only Java 8**

**MinecraftForge requires Java version 8**.  
Some of the code in forge does not work in newer versions of java (9, 10, etc) currently. [Best source found atm.](https://github.com/MinecraftForge/MinecraftForge/issues/6051#issuecomment-521008733)  

Vanilla Minecraft can work just fine with newer java versions (9 - 13), and that is why vanilla instances in GDLauncher work from the start if your system already has one of these.

---  

### **Why Hotspot and not Eclipse (OpenJ9)**

**OpenJ9** changes how some of the JVM code works to try and optimize memory use and speed of code. This breaks things that Forge uses in the default Java code base causing all kinds of trouble.  

[cpw/modlauncher/forge/OpenJ9 forced crash commit](https://github.com/cpw/modlauncher/commit/1f9473a28ad910ef42539f7f789f63afa4cdbf8d)  

<strong>[**Forge does not like Eclipse OpenJ9 JVM, do not use it**](img/java-64-bit-installers/minecraftForgeOpenJ9.png)</strong>  
![**Forge does not like Eclipse OpenJ9 JVM, do not use it**](img/java-64-bit-installers/minecraftForgeOpenJ9.png)

We suggest you use **AdoptOpenJDK HotSpot** instead of **Oracles Java**.  
Oracles site is hard to find the correct installer (which many users have failed at) causing trouble for lots of users.  
**AdoptOpenJDK** is compiled from the same open source code as **Orcles Java**. The only diffence is Orcle makes a few minor additions and tweaks specific to their needs.


---  

Jump to the instructions:  
- [Windows](#Windows)  
- [MacOS](#macos)  
- [Linux](#linux)  

---  

## **Windows**  

Download the AdoptOpenJDK linked here: [OpenJDK 8 (LTS)][AdoptOpenJDK] if you have not already done so.  

Run the installer.  
Note the **Location**(path) the installer shows it is going to use. You will need this later in GDLaunchers settings.  

Default install **location**(path) should look close to this path:   
`C:\Program Files\AdoptOpenJDK\<jdk|jre>-<version>-hotspot\`  

![Adopt Installer Path](img/java-64-bit-installers/windowsAdoptopenjdkInstaller.png)  

Next steps:  
[Change java path in GDLauncher][CustomPath#windows]  

---  

## **MacOS**  

Download the AdoptOpenJDK linked here: [OpenJDK 8 (LTS)][AdoptOpenJDK] if you have not ready done so.  

Run the installer.  

Note the **Location**(path) the installer shows it is going to use. You will need this later in GDLaunchers settings.  

Default install **location**(path) should look close to this path:   
`/Library/Java/JavaVirtualMachines/adoptopenjdk-<version>.<jdk|jre>/`  
![appleJavaLocation1of2](img/check-java-version/appleJavaLocation1of2.png)  
![appleJavaLocation2of2](img/check-java-version/appleJavaLocation2of2.png)  

The full file path to your Java will look like this:  
`/Library/Java/JavaVirtualMachines/adoptopenjdk-<version>.<jdk|jre>/Contents/Home/bin/java`  

Mine looks like this:  
`/Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home/bin/java`  

Next steps:  
[Change java path in GDLauncher][CustomPath#macos]  

---  

## **Linux**  

It is best to use the package manager for your specific distro to install and update java. Here is a list of some of the common distro commands.  

You will need the full path to **java 8** if you have more then one version installed and java 8 is not the default.  

**Arch Linux / Manjaro**  
`sudo pacman -S jre8-openjdk` or `yay -S jdk8-openjdk`  

**Debian / Ubuntu**  
`sudo apt-get install openjdk-8-jre`  

**RHEL / Fedora**  
`sudo dnf install java-1.8.0-openjdk`  

**Other Sources**  
- AdoptOpenJDK: [OpenJDK 8 (LTS)][AdoptOpenJDK]. [(**Forge does not like OpenJ9 do not use it**)](img/java-64-bit-installers/minecraftForgeOpenJ9.png)  
Linux RPM and DEB installer packages Instructions:    
[https://adoptopenjdk.net/installation.html#linux-pkg](https://adoptopenjdk.net/installation.html#linux-pkg)  


- Oracle [Java 8](https://www.java.com/en/download/manual.jsp).  


After you have **java 8** installed and have the path to it we need to change GDLauncher to use it.

Next steps:  
[Change java path in GDLauncher][CustomPath#linux]  

---  

### Oracle installer  

Please use **AdoptOpenJDK** instead.

- Windows
    - Oracle [Java 8](https://www.java.com/en/download/manual.jsp). Grab the one listed as: **Windows Offline (64-bit)**.  
    Default path: `C:\Program Files\Java\jre1.8.0_XXX\bin\java.exe`  

- OSX
    - Oracle [Java 8](https://www.java.com/en/download/manual.jsp).  
`/Library/Java/JavaVirtualMachines/jdk1.8.0_<version>.jdk/Contents/Home`  

---  

**Notes:**  
 - You need the 64-bit version of java to use anything above 4GB of RAM. 

 - [Java Virtual Machine (JVM)](https://www.javaworld.com/article/3272244/what-is-the-jvm-introducing-the-java-virtual-machine.html) - It basically translates the java code into native code for your specific operation system (OS).  
 
 - Java has [Long Term Support (LTS)](https://en.wikipedia.org/wiki/Long-term_support) versions, and only those should be used unless your a programmer.  
 [Java LTS versions](https://en.wikipedia.org/wiki/Java_version_history) are: 8, 11, 17 (planned).  

---  
