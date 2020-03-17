In some cases it can happen that the launcher is not able to create the link of the instance on your desktop. This may be caused by quite a lot of factors.

Internally the launcher uses the powershell (on Windows) and the default terminal (on MacOS and Linux).

---  

## Windows  

To be able to work correctly, the PowerShell must be installed on the system. The PowerShell is supported from **Windows 7 SP1** onwards so if you have an older version of Windows, you might not be able to use this feature.

For a complete list of supported systems, click [here](https://docs.microsoft.com/en-us/powershell/scripting/setup/windows-powershell-system-requirements?view=powershell-6)

If you are sure your operating system meets the above requirements but still doesn't work, please refer to [this](https://github.com/gorilla-devs/GDLauncher/wiki/Troubleshooting)

---  

### Desktop Folder Location  

If your desktop folder does not exist on the C drive in the default location, it will fail to create link.  
`C:\users\<USERNAME>\Desktop\`

You can create a sym link here to your real Desktop folder and that should fix it.  

---  

## MacOS  

Work in progress  

## Linux  

Work in progress  