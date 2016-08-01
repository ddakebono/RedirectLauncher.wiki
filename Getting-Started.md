Thanks for choosing to use my launcher!

Before we get started you're gonna need to have a web server ready to go.  
The web server will be used to store our patchdata file that the launcher will fetch.  
This file contains all the settings that the launcher needs to both update, and launch Mabinogi.  

When you downloaded the launcher from Github you should have received an empty patchdata file.  

It should look something like this:

>patch_accept=1  
>local_version=232  
>local_ftp=mabipatch.nexon.net  
>main_version=232  
>main_ftp=mabipatch.nexon.net  
>launcherinfo=162  
>redirectlauncherver=1  
>redirectlauncherrepo=http://your.site.here/patchdata/launcher/  
>redirectlaunchername=A cool launcher  
>redirect_mod_version=1  
>redirect_mod_repo=http://your.site.here/patchdata/  
>redirect_launcher_webpage=https://your.site.here/launcher  
>login=0.0.0.0  
>login_port=11000  
>arg=chatip:0.0.0.0 chatport:8002 setting:"file://data/features.xml=Regular, USA" resourcesvr:"http://your.site.here/resources/"  
>lang=patch_langpack.txt

For a full breakdown of the field visit [here](https://github.com/ripxfrostbite/RedirectLauncher/wiki/Patchdata-Breakdown)

Once you have this file configured you'll need to make it publicly accessible on your web server.  
If you also plan on making use of the extra functions, such as mod package files, and launcher self updates (Recommended) you will need to add the relevent folders.

The folder structure is fairly simple.

For launcher self updates they need to be in the format of launcher-X.exe, where X is the version number, then adjust the patchdata with the new version number.  
All launcher updates will be contained in the folder defined in the patchdata file for redirectlauncherrepo.

Mod package files work very similar, the need to be inside a package folder at the location referenced by redirect_mod_repo.  
Their format is modpack-X.pack, where X is the version again.

At this point the launch should be able to update itself and download the modpack files.  
If you don't care for either of these functions just empty the respective field in the patchdata, that function will be disable.  

The launcher webpage is just a standard WebBrowser element, the only specific thing to make it better is that your webpage should contain  
`<meta http-equiv="X-UA-Compatible" content="IE=9">`  
This ensures that the page will use modern rendering, this allows the use of bootstrap and other frameworks without workarounds.













