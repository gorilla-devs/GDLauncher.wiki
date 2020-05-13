# Upgrade Guide for 0.12.4 -> 1.X.X

Finally our biggest update is out!

Sadly instances for 0.12.4 are not compatible with the new 1.X.X update, but you can migrate them manually.

When updating from **0.12.4** to **1.X.X**, the old launcher won't be uninstalled, so you can **export old instances** and **import them into the new launcher**. This is the best way that we suggest using to migrate instances (only available for forge/modpacks).

If you are unsure what to do, **join our [Discord](https://discord.gg/4cGYzen) and ask for help!**

## Automatic Migration (only for forge/modpacks)

1) Open old GDLauncher
2) Open new GDLauncher
3) Export each instance from the old launcher by right clicking on it -> export. When it asks to select some files, select everything and continue the procedure.
4) Go to the new launcher and import all the exported zips by clicking on the + icon in the bottom left corner -> import.
5) Test every instance and make sure the migration went fine.
6) If everything imported correctly, go to the old launcher -> settings and click "Clear All". After that, uninstall the old launcher.

## Manual Migration for vanilla
If export/import for some reasons didn't work or you have a vanilla instance, you can still migrate it by copying the files.

1) Open old GDLauncher
2) Open new GDLauncher
3) Open the instance folder in the old launcher (right click and select open folder). Then go ahead and copy the "saves" folder and "options.txt" file and paste them into a folder in your Desktop.

### If it's a modpack
4) Now go to the new launcher and create a new modpack with the same versions as before by clicking the + icon and select "Browse Modpacks", then look for the same modpack and install it
5) Right click the new instance and select "Open Folder"
6) Paste the previously copied things in there ("saves" and "options.txt")

### If it's not a modpack
4) Check the minecraft version of the old instance by right clicking it on the old launcher, and the forge version (if any)  by going into "Manage"
5) Go to the new launcher, click the + icon and select "Empty Instance". Now select the same versions and install the instance.
6) Right click the new instance and select "Open Folder"
7) Paste the previously copied things in there ("saves" and "options.txt")

If everything did go correctly, go to the old launcher -> settings and click "Clear All". After that, uninstall the old launcher.