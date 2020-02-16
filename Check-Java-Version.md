### How to check the default version of java your system is using

---  

More then one version of java can be installed on your system but one is the default one on the system path. Using other versions just require using the full path to them and not a generic JAVA_HOME or other path option.

Here is how to check what your system currently has as a default java version.

  - [Windows](#windows-check-java-version)  
  - [Mac OSX](#macosx-check-java-version)  
  - [Mac OSX Java Locations](#macosx-java-locations)  
  - [Linux](#linux-check-java-version)  

---  

### Windows Check Java Version  

Open your start menu and type in `CMD` to bring up the command prompt application and run it.  


You can do this by ether clicking the window icon and start typeing or click the windows key on your keyboard an start typing.  

![Windows Start Menu Search CMD](/img/check-java-version/cmdOpen.png)  


Then type in `java -version` and hit your enter key.  

![CMD Java -Version](/img/check-java-version/cmdJavaVersion.png)  


It will display a text response along the lines of this.  

![CMD Java Output](/img/check-java-version/cmdJavaVersionOutput.png)    


This shows the version is 1.8.0_221 (java 8, the second number is the consumer displayed name when you download and install it), and it is Hotspot JVM 64-bit version. Other version of java might display a different response but should be very similar.  

---  

### MacOSX Check Java Version  


Top left click the apple logo > select System Preferences...  

![Apple System Prefs](/img/check-java-version/appleMenuSystemPreferences.png)  


There should be an icon for java in the prefence window that looks like this. Click and open it.  

![System Prefs Java Icon](/img/check-java-version/appleJavaIcon.png)  


Click over to the Update tab in the java control panels window.  

![System Prefs Java Update Tab](/img/check-java-version/appleJavaUpdateTab.png)  

The version should be listed here.  
`Java 8 Update 151` is the one shown in this example. So when asked for the version of java I have, I would respond with that.  

---  

### MacOSX Java Locations  

One of the main locations where java versions are installed on OSX is:  
`/Library/Java/JavaVirtualMachines/`  
Note: that is for JDKs not JREs.  
![appleJavaLocation1of2](/img/check-java-version/appleJavaLocation1of2.png)  

Any folders inside this folder should be a valid version of java.  
Example version: `jdk1.8.0_212.jdk`  
![appleJavaLocation2of2](/img/check-java-version/appleJavaLocation2of2.png)  

Your GDL settings probably have something like this set:  
`/usr/bin/java`  
![gdlJavaJavaCustomPath](/img/check-java-version/gdlJavaJavaCustomPath.png)  

Click the folder icon to the right of "Java custom Path" and nativate to the path: `/Library/Java/JavaVirtualMachines/jdk1.8.0_XXX.jdk/Contents/Home/bin/java`  
`XXX`= Replace with number from the folder shown above for `JavaVirtualMachines`.  

<br>  
<br>  
<br>  
<br>  

Refernce: [AdoptOpenJDK for Mac](https://adoptopenjdk.net/installation.html#macos-pkg) down at the bottom.  

---  

### Other MacOSX Commands  

In Terminal:  
`whereis java`  
output should be: `/usr/bin/java` 

---  

In Terminal:  
`/usr/libexec/java_home`  
Example output: `/Library/Java/JavaVirtualMachines/jdk1.8.0_XXX.jdk/Contents/Home`  

Use `/usr/libexec/java_home -v 1.8` command on a terminal shell to figure out where is your java 1.8 home directory.  

If you just want to find out the home directory of your most recent version of java, omit the version. e.g. `/usr/libexec/java_home`  

---  

### Linux Check Java Version  

  1. Open a Linux command prompt.  
  2. Enter the command `java -version`.  
  3. If Java version is installed on your system, you see a Java installed response. Check the version number in the message.  
  4. If Java is not installed on your system, use your package manager (DPKG, APT, YUM, ETC) to install the correct version that matches your applications min/max version requirements. OpenJRE / OpenJDK.  

---  
