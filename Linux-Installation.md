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
deuxvis@linuxbox:~$ mkdir /tmp/smashphyro
deuxvis@linuxbox:~$ cd /tmp/smashphyro
deuxvis@linuxbox:/tmp/smashphyro$ wget -q https://raw.githubusercontent.com/waggz81/smashphyro-modpack/master/manifest.json
```

  * Download curseDownloader from github. It requires python 3.4 and a few modules, so follow its setup instructions : https://github.com/TOLoneWolf/curseDownloader#setup-for-source-script
```shell
deuxvis@linuxbox:/tmp/smashphyro$ cd ..
deuxvis@linuxbox:/tmp$ wget https://github.com/TOLoneWolf/curseDownloader/archive/master.zip
deuxvis@linuxbox:/tmp$ unzip master.zip 
deuxvis@linuxbox:/tmp$ sudo apt-get install python3 python3-tk python3-pip
deuxvis@linuxbox:/tmp$ sudo pip3 install -r curseDownloader-master/requirements.txt
```
  
  * Then use curseDownloader to fetch the mods files.
```shell
deuxvis@linuxbox:/tmp$ cd smashphyro
deuxvis@linuxbox:/tmp/smashphyro$ python3 ../curseDownloader-master/downloader.py --manifest ./manifest.json
```
Then just click the 'Download mods' button and wait for it to complete - it should display "Unpacking Complete", and the mod files should have been fetched into a "minecraft/mods" subfolder.
You can then close the curseDownloader window.

  * Install MultiMC from https://multimc.org/#Download, choosing the appropriate package for your Linux distribution.
```shell
deuxvis@linuxbox:/tmp$ wget https://files.multimc.org/downloads/multimc_1.1-2.deb
deuxvis@linuxbox:/tmp$ sudo dpkg -i multimc_1.1-2.deb
```
  * Launch MultiMC, the first time it will download and/or setup itself, potentially asking you for a few settings on the way.
```shell
deuxvis@linuxbox:/tmp$ /opt/multimc/run.sh
```
  * Click "Add instance".

Choose the name you want, but don't use spaces in the name. I'd use "Smashphyro".

In the "Vanilla Minecraft (select version)" field, select the version needed by the modpack - you can find it in the manifest.json file. Currently it is "1.12.2".

  * **To be Continued...**
