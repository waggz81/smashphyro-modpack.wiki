# Linux Installation

The Twitch launcher app only runs on windows, but you can do a semi-automatic installation of the modpack on Linux.

This how-to was inspired by Draconicrose's youtube tutorial, if you rather watch a video than read this, check it out - although some part are a bit outdated : https://www.youtube.com/watch?v=h_ffMB_oN90

## Tools and files needed :

  * The latest version of the modpack manifest.json from github - download it to your disk https://raw.githubusercontent.com/waggz81/smashphyro-modpack/master/manifest.json

  * curseDownloader to fetch all the mods for you. https://github.com/TOLoneWolf/curseDownloader

  * MultiMC as a launcher https://multimc.org
  
## Procedure :

  * Download the modpack manifest.json to a temporary place on your filesystem.
```shell
deuxvis@linuxbox:~$ cd /tmp
deuxvis@linuxbox:/tmp$ wget -q https://raw.githubusercontent.com/waggz81/smashphyro-modpack/master/manifest.json
```

  * Download curseDownloader from github. It requires python 3.4 and a few modules, so follow its setup instructions : https://github.com/TOLoneWolf/curseDownloader#setup-for-source-script
```shell
deuxvis@linuxbox:/tmp$ wget https://github.com/TOLoneWolf/curseDownloader/archive/master.zip
deuxvis@linuxbox:/tmp$ unzip master.zip 
deuxvis@linuxbox:/tmp$ sudo apt-get install python3 python3-tk python3-pip
deuxvis@linuxbox:/tmp$ sudo pip3 install -r curseDownloader-master/requirements.txt
```
  
  * Then use curseDownloader to fetch the mods files.
```shell
deuxvis@linuxbox:/tmp$ mkdir smashphyro
deuxvis@linuxbox:/tmp$ cd smashphyro
deuxvis@linuxbox:/tmp/smashphyro$ python3 ../curseDownloader-master/downloader.py --manifest ../manifest.json
```
Then just click the 'Download mods' button and wait for it to complete.

  * Install MultiMC
**To Do, complete the page**