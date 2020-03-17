### How to check default java version  

---  

More then one version of java can be installed on your system, but one is the default if path is not overriden. Using other versions just require using the full path to them and not a generic JAVA_HOME or other path option.

Here is how to check what your system currently has as a default java version.

  - [Windows](#windows)  
  - [Mac OSX](#macos)  
  - [Mac OSX Java Locations](#macos-java-locations)  
  - [Linux](#linux)  

---  

### Windows  

Open your start menu and type in `CMD` to bring up the command prompt application and run it.  


You can do this by ether clicking the window icon and start typeing or click the windows key on your keyboard an start typing.  

![Windows Start Menu Search CMD](img/check-java-version/cmdOpen.png)  


Then type in `java -version` and hit your enter key.  

![CMD Java -Version](img/check-java-version/cmdJavaVersion.png)  


It will display a text response along the lines of this.  

![CMD Java Output](img/check-java-version/cmdJavaVersionOutput.png)    


This shows the version is 1.8.0_221 (java 8, the second number is the consumer displayed name when you download and install it), and it is Hotspot JVM 64-bit version. Other version of java might display a different response but should be very similar.  

---  

### MacOS  


WIP - Needs new instructions for newer versions of MacOS. Old instructions do not work.

just look in this folder:  
`/Library/Java/JavaVirtualMachines/`

In Terminal type:  
`/usr/libexec/java_home`  

Possibly the default java 11 install in MacOS (dont want this for Modded minecraft):  
`/System/Library/Frameworks/JavaVM.framework/Versions/Current/Commands/java`  

---  

### MacOS Java Locations  

Java will install in this location:  
`/Library/Java/JavaVirtualMachines/`  
![appleJavaLocation1of2](img/check-java-version/appleJavaLocation1of2.png)  

Any folders inside this folder should be a valid version of java.  
Example version: `jdk1.8.0_212.jdk`  
![appleJavaLocation2of2](img/check-java-version/appleJavaLocation2of2.png)  

Your GDL settings probably have something like this set:  
![/usr/bin/java](img/check-java-version/gdlJavaJavaCustomPath.png)  

Click the folder icon to the right of "Java custom Path" and nativate to the path: `/Library/Java/JavaVirtualMachines/adoptopenjdk-<version>.jdk/Contents/Home/bin/java`  

`<version>` is a place holder. You need to replace it with the correct text like so:  
`/Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home/bin/java`  

<br>  

Refernce: [AdoptOpenJDK for Mac](https://adoptopenjdk.net/installation.html#macos-pkg) down at the bottom.  

---  

### Other MacOS Commands  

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

### Linux  

  1. Open a Linux command prompt.  
  2. Enter the command `java -version`.  
  3. If Java is installed on your system, you will get a response that contains the version number in the message.  
  4. If Java is not installed on your system, you will need to install one.  
  [See this link for how to install java](java-64-bit-installers)  

---  
