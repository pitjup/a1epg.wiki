# 1. Introduction
a1epg an automatic EPG grabber for [tvheadend](https://tvheadend.org/) server.

# 2. Background
The python script `tv_grab_at_a1` extracts EPG information an channel icons for the austrian IPTV provider A1 and generates an XML based on XMLTV. This information can be passed to the [tvheadend](https://tvheadend.org/) server using the `xmltv.sock` socket.

To use the `xmltv.sock` socket, it has to be actived within the [tvheadend](https://tvheadend.org/) server.

As there is an tvheadend addon for kodi, this EPG grabber can also be used with kodi or with any distribution, that is based on kodi, like osmc or OpenElec.

The behaviour of the program can be controlled using a [[configuration file|configuration file]].
# 3. Installation
A debian package can be found under [releases](https://github.com/pitjup/a1epg/releases). The [[installation|installation]] page has detailed information.

# 4. Usage
Usually the program should be run via _cron_. 

## 4. 1. Linux based on Debian
The following entry is automatically added to run the script at 3 a.m. and to pass the xml via a socket to the [tvheadend](https://tvheadend.org/) server
_00 3 * * * root /usr/bin/tv_grab_at_a1 -U /home/hts/.hts/tvheadend/epggrab/xmltv.sock_
## 4.2. Other linux operating systems
You need to manually add a line to the crontab configuration file


