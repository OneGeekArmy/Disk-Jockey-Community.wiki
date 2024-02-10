# Disk Jockey for macOS

<img width="832" alt="A screenshot of Disk Jockey in simple mode" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/66e4fc2d-86ad-4919-922d-094ccfe4ab5c">

## Image Creator
Disk Jockey can create images in the following formats:  

<img width="40" alt="happy-macos" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/d7d0a5d3-2bf1-4427-b117-e42618e9736c">

Macintosh:
- Device images for use with [BlueSCSI](https://github.com/erichelgeson/BlueSCSI) and [PiSCSI / RaSCSI](https://github.com/akuker/RASCSI/wiki). It can even partition them for you!
- Volume images for [Floppy Emu](https://www.bigmessowires.com/floppy-emu/) and emulators like [Basilisk II](https://basilisk.cebix.net) and [Mini vMac](https://www.gryphel.com/c/minivmac/).

<img width="40" alt="apple2" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/4b71f723-1248-4e9f-acc7-4f93955c2dc8">

Apple II:
- Image sets for [SP2SD](https://ameblo.jp/keroxiee1016/entry-12819341808.html)
- ProDOS floppy images and hard drives
- DOS 3.3 floppy images

<img width="40" alt="amiga" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/0bd19ccb-4014-46d9-9dc5-45786b045317">

Amiga:
- ADF floppy images
- HDF disk images (WinUAE)

<img width="40" alt="akai-logo" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/03df13f6-b1ca-412b-9601-39e201bfbe90">

Akai Samplers:
- Disk images to use in samplers

And also completely blank images full of zeroes (a bit like the dd command would do in Unix, but faster).

## Disk-O-Matic (the image analyzer)

Disk Jockey also analyzes images that either contain a single volume, or entire devices. It can show the contents, and very often extract files from, the following:

<img width="40" alt="happy-macos" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/d7d0a5d3-2bf1-4427-b117-e42618e9736c">

Macintosh:
- HFS volumes and partitions
- MFS volumes and partitions  
- Images in Disk Copy 4.2 format
- Many ISO and Toast images

<img width="40" alt="apple2" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/4b71f723-1248-4e9f-acc7-4f93955c2dc8">

Apple II:
- ProDOS volumes and partitions
- DOS 3.3 volumes
- Images in 2IMG format

<img width="40" alt="amiga" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/0bd19ccb-4014-46d9-9dc5-45786b045317">

Amiga:
- ADF floppy images
- HDF disk images (WinUAE)
- Partitions inside hardfiles (like those created by HDInstTools in the Workbench)

And it can perform a few neat tricks like converting an existing image that works on Basilisk II into an image that works on BlueSCSI or PiSCSI / RaSCSI, or replacing your Lido SCSI driver by a classic driver that will improve performance in modern solutions.

All versions of Disk Jockey are free 🎉, but you can always buy me a coffee if you want:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Y8Y8G7OKO)

If you like it, say hi on [Twitter](https://twitter.com/OneGeekArmy), on [Mastodon](https://mastodon.social/@onegeekarmy) or send an e-mail to dj at onegeekarmy.eu (in one word). I'm OneGeekArmy#1358 on Discord.

## Download

<img width="40" alt="macos" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/495f7ea6-7cc3-4283-a492-6699e7f2566f">

### macOS 10.13 to macOS 14

**[Disk Jockey](https://diskjockey.onegeekarmy.eu/files/diskjockey/Disk-Jockey.app.zip)** (includes [Disk Jockey Jr](/help/djjr))

Disk Jockey 2.5 runs on the following macOS versions:
- 10.13 High Sierra
- 10.14 Mojave
- 10.15 Catalina
- 11 Big Sur
- 12 Monterey
- 13 Ventura
- 14 Sonoma

It runs natively on Intel and Apple Silicon machines. It supports Dark Mode 🤘. It has been [notarized](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution) by Apple so you know it won't mess anything up.

Note that you will need to move it outside of your `Downloads` directory (`/Applications/` or `~/Applications/` would be good places).  

Check out the [Release Notes](https://diskjockey.onegeekarmy.eu/files/diskjockey/Disk-Jockey.app.html) and the [Help pages](/help/help).

### Older Versions

**[Disk Jockey 2.5](https://diskjockey.onegeekarmy.eu/files/older/Disk-Jockey-v2.5.zip)** (includes [Disk Jockey Jr](/help/djjr))  
**[Disk Jockey 2.1](https://diskjockey.onegeekarmy.eu/files/older/Disk-Jockey-v2.1.zip)** (includes [Disk Jockey Jr](/help/djjr))  
**[Disk Jockey, the original version](https://diskjockey.onegeekarmy.eu/files/older/Disk-Jockey-v1.zip)**

<img width="40" alt="macosx" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/5bedc5cc-3228-4ec9-88bc-9704db5b8b04">

### Mac OS X 10.4 or higher

**[Disk Jockey 1999](https://diskjockey.onegeekarmy.eu/help/dj1999.html)**: for PowerPC and Intel Macs

<img width="40" alt="terminal" src="https://github.com/OneGeekArmy/Disk-Jockey-Community/assets/95427415/2ce1bbf7-5571-4925-8d62-316a9c07ea93">

### macOS Command Line (10.11 and up)

**[Disk Jockey Jr](/help/djjr)**: if you prefer to use the command line or wish to automate your disk image creation

--- 

## Help

[Here is some documentation](/help/help). As you'll notice, Disk Jockey has grown a lot since [#Marchintosh 2022](https://twitter.com/search?q=%23MARCHintosh2022&src=hashtag_click), and so has its bag of tricks. 

## Pre-made images

If you want to get started quickly with disk images on BlueSCSI before building your own with Disk Jockey, links to pre-made images are available on the [BlueSCSI documentation page](https://bluescsi.com/docs/BlueSCSI-Images).

## A bug to report? An enhancement to suggest?
Disk Jockey has a [dedicated page on GitHub](https://github.com/OneGeekArmy/Disk-Jockey-Community/issues) where you can report bugs or suggest new features.
