After you successfully setup your first Shoebill Server, you will want to configure it properly.

# SAMP Configuration

Make sure that you change the RCON password in the server.cfg file. If you want, you can add some filterscripts or even an full pawn gamemode. Shoebill can work with Pawn scripts side-by-side.

# Shoebill Configuration

## Shoebill.yml
Open shoebill/shoebill.yml with your favorite text editor and change the ```serverCodepage``` to a matching one for you language. Shoebill uses Codepage 1252 as default which is fine for most languages in Western Europa.

If you use Maven (which is recommended), you can change your repository path by uncommenting line 21 and adding the path between the two strokes. The default path for Maven under windows is C:\Users\\[Username]\\.m2\repository.

## Resources.yml
Open shoebill/resources.yml with your favorite text editor and you will be able to change the following things:

* ```repositories```: Maven repository list (No need to change that)
* ```cacheUpdatePolicy```: Update interval (if not in ```offlineMode```)
* ```offlineMode```: When this is enabled, Shoebill will not check for updates and will use the cached files. This will result in faster startup times.
* ```runtimes```: Your needed libraries at runtime, for example the mysql connector. (If you use maven, you will not need this because Shoebill will resolve the dependencies automatically)
* ```plugins```: Additional plugins written for Shoebill (e.g. MK’s Plugin Manager)
* ```gamemode```: Your gamemode (put it into the shoebill/gamemodes folder and add the filename to the resources.yml). If you use Maven you don’t need to copy it into the gamemodes folder. You can just use this format: groupId:artifactId:version and Shoebill will find it in your repository path.

## JVM_Options.txt

Here you can pass additional options to the Virtual Machine. You can also enable debugging by changing this file.
