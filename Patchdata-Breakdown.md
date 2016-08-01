Patch_accept
------------
Patch_accept is a field from the official patchdata files, I believe it tells the launcher to patch or not.  
In this launcher if it is 0 the launcher will not start the patch download.

Local_version and Local_ftp
---------------------------
This fields are unused and in official files seem to always be the same as the main ones.

Main_version and Main_ftp
-------------------------
These fields tell the launcher which version the client should be and where to get it's updates from.  

Launcherinfo
------------
This tells the official launcher which version it should be.

Redirectlauncherver
-------------------
This is used by this launcher for it's version info

Redirectlauncherrepo
--------------------
This field is used to tell the launcher where it should find it's updates.

redirectlaunchername
--------------------
This field is used to set the name that appears at the top of the launcher.

redirect_mod_version
--------------------
This field tells the launcher which version the modpack should be

redirect_mod_repo
-----------------
This tells the launcher where the modpack files will be found, the directory enter should contain a folder called package, that folder is where modpack files go.

Redirect_launcher_webpage
-------------------------
This tells the launcher which page to load into the WebBrowser element

Login
-----
This is the IP or domain used to reach your login server

Login_port
----------
This the the port that your login server is running on

arg
---
This line contains all the additional arguments the client can take, such ass chatip, chatport, setting, and resourcesrv.  
Chatip is the IP or domain of your Messenger server, chatport is the port that runs on.(chatip:0.0.0.0 chatport:8002)  
Setting is the region setting for the features.xml files (setting:"file://data/features.xml=Regular, USA")  
Resourcesvr is the domain where the client will check for missing files, such as music. (resourcesvr:"http://your.site.here/resouces")  

lang
----
This field is from official and isn't used.





