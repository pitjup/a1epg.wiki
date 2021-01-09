# Introduction
tv_grab_at_a1 is an automatic EPG grabber for [tvheadend](https://tvheadend.org/) server
# Background
[[my internal link|internal-ref]]
tv_grab_at_a1 extracts EPG information an channel icons for the austrian IPTV provider A1 and generates an XML based on XMLTV. This information can be passed to the [tvheadend](https://tvheadend.org/) server using the `xmltv.sock` socket.

The behaviour of the program can be controlled using a configuration file.
# Usage
Usually the program should be run via _cron_.
## Linux based on Debian
The following entry is automatically added to run the script at 3 a.m. in the night and to pass the xml via a socket to the [tvheadend](https://tvheadend.org/) server
_00 3 * * * root /usr/bin/tv_grab_at_a1 -U /home/hts/.hts/tvheadend/epggrab/xmltv.sock_
## Other linux operating systems
You need to manually add a line to the crontab configuration file
## Parameters
The following parameters are supported
### -c | --config_file _<config_file>_
# Configuration
## Linux based Debian
The configuration file is _/etc/tv_grab_at_a1.conf_
## Other linux operation systems
If you place the configuration file at a different location, you have tell that location by using the _-c_ or _--config_file_ parameter.


