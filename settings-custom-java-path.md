## Custom Java Path  

---  

[//]: # "Internal Link List below:"
[faq_settings_crash]: FAQ-Frequently-Asked-Questions#crash-when-opening-settings

---  

You will need **Java 8 Hotspot 64-bit**.  
Please see this link for installers:  
[Java 64-bit Installers](java-64-bit-installers)  

--- 

Jump to instructions for:
- [Windows](#windows)  
- [MacOS](#macos)  
- [Linux](#linux)  

---  

<br />
<br />
<br />

## **Windows**  

Go into GDLaunchers (GDL) **settings** (gear icon).  
![GDL Main Window](img/settings-custom-java-path/gdlMainWindowExamples.png)  

---  

If you get a crash message at this point, simply logout and back into GDLauncher.    
[Crash When Opening Settings][faq_settings_crash]  

---  

Go to the java tab on the left.  
Click the toggle button on the right side of **Autodetect Java Path** to its off (grey) position.  
 
![GDL Toggle Java Auto Detect](img/settings-custom-java-path/javaTabToggleAutodetect.png)  

A new section will show up just below it called **Java Custom Path**.  
Click the blue folder icon on the right side.  
![Browse For Java Button](img/settings-custom-java-path/gdlJavaTabCustomJavaPath.png)  

Navigate to the folder where **java** is installed in the window that just opened.  
In our case it should be similar to:  
`C:\Program Files\AdoptOpenJDK\<jdk|jre>-<version_number>-hotspot\`  
Go to the **bin** folder inside of that folder.  
Then finally select the **java** executable and click open.  
![Java Browser](img/settings-custom-java-path/gdlJavaTabJavaBrowserWindow.png)  

The full path inside the input box, just left of the blue button we pressed should look similar to this:  
`C:\Program Files\AdoptOpenJDK\jdk-8.0.242.08-hotspot\bin\java.exe`  

---  

<br />
<br />
<br />

## **MacOS**  

Go into GDLaunchers (GDL) **settings** (gear icon).  
![GDL Main Window](img/settings-custom-java-path/gdlMainWindowExamples.png)  

---  

If you get a crash message at this point, simply logout and back into GDLauncher.    
[Crash When Opening Settings][faq_settings_crash]  

---  

Go to the java tab on the left.  
Click the toggle button on the right side of **Autodetect Java Path** to its off (grey) position.  
 
![GDL Toggle Java Auto Detect](img/settings-custom-java-path/javaTabToggleAutodetect.png)  

A new section will show up just below it called **Java Custom Path**.  
Click the blue folder icon on the right side.  
A new window will show. Use this to select the **java** file inside:  
`/Library/Java/JavaVirtualMachines/adoptopenjdk-<version>.<jdk|jre>/Contents/Home/bin`  
`<version>` and `<jdk|jre>` are place holders.  

This is what my path to java looks like when i am finished:  
`/Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home/bin/java`  
You should end up with a similar path if not the same path.  
![Browse For Java Button](img/settings-custom-java-path/gdlJavaTabCustomJavaPath.png)  

Folders of different Java versions should be found here in this folder:  
`/Library/Java/JavaVirtualMachines/`  
Most likely you will only have one folder there with **adoptopenjdk** in the name.
![appleJavaLocation1of2](img/check-java-version/appleJavaLocation1of2.png)  
![appleJavaLocation2of2](img/check-java-version/appleJavaLocation2of2.png)  








[Example paths for mac java can be found here atm](check-java-version#macos-java-locations)  

---  

<br />
<br />
<br />

## **Linux**  

Go into GDLaunchers (GDL) **settings** (gear icon).  
![GDL Main Window](img/settings-custom-java-path/gdlMainWindowExamples.png)  

---  

If you get a crash message at this point, simply logout and back into GDLauncher.    
[Crash When Opening Settings][faq_settings_crash]  

---  

Go to the java tab on the left.  
Click the toggle button on the right side of **Autodetect Java Path** to its off (grey) position.  
 
![GDL Toggle Java Auto Detect](img/settings-custom-java-path/javaTabToggleAutodetect.png)  

A new section will show up just below it called **Java Custom Path**.  

This is where you will set which java GDL will use.

You can ether:  
1. Type/paste the full path of the executable(Java) in the dark blue input box area.  
2. Click the blue folder icon on the right side, and navigate to it.  

---  
