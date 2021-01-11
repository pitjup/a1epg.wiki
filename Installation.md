# 1. Debian
In case you use a linux, which uses the Debian package manager, just download the debian `*.deb` package unter [releases](https://github.com/pitjup/a1epg/releases).

You can use the following command to download a package using a shell

`wget https://github.com/pitjup/a1epg/releases/download/V1.0/a1epg_1.0_all.deb`

## 1.1. Installation
To install the package use the following command in a shell

`sudo dpkg -i a1epg_1.0_all.deb`

Make sure to speciffy correct name of the package, which you just downloaded.

## 1.2. Remove
To remove the package use the following command in a shell

`sudo dpkg -r a1epg`