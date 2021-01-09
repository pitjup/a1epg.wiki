# Overview
The values within the configuration file are checked by the program. In case some parameters are missing or do not have correct values, an error will be written to the _syslog_ and the parameters will be added or corrected with a default value. In case the whole configuration file is missing, it will be created with default values.

The configuration file uses the following sections
## [Channel]
For each channel an entry is automatically created by the program, in case it is missing. For each channel it can be decided how much EPG information should be retrived
> 0: No EPG information is retrived for this channel

> 1: Reduced EPG information. The following information is retrived

* Schedule title

* Start time

* End time

> 2: Full EPG information. This includes all previous information plus the following information

* Description of the schdule

* Picture of the schedule

## [EPG]

## [Logging]

# Location
## Linux based Debian
The configuration file is located at _/etc/tv_grab_at_a1.conf_
## Other linux operation systems
If you place the configuration file at a different location, you have tell that location by using the _-c_ or _--config_file_ parameter.