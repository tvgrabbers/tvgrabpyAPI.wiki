##The Options
There are options to use on the command line, others you use in your configuration file, global or for just one channel. Or you can use them in all of those circumstances. Location will tell you. The header is the name to use in your configuration, any commandline options are given separatly after Commandline and often have hivens in stead of underscores.

####help
* Location: Commandline  
* Commandline: `--help, -h`  
 
####version
* Location: Commandline  
* Commandline: `--version, -V`  

Display frontend and API version
 
####description
* Location: Commandline  
* Commandline: `--description`  

Display a short description of the frontend

####long_descr
* Location: Commandline  
* Commandline: `--long-descr, -d`  

Display a more extensive description of the API
 
####capabilities
* Location: Commandline  
* Commandline: `--capabilities`  

Does return:
```
baseline
cache
manualconfig
preferredmethode
```
  
####preferredmethod
* Location: Commandline  
* Commandline: `--preferredmethod`  

Does return:
```
allatonce
```
####language
* Location: Commandline , Global 
* Commandline: `--language, -l`
* Values: (two char string) at present: `en|nl`
* Default: en

Sets the language for log and most messages

####show-sources
* Location: Commandline  
* Commandline: `--show-sources`  

List all sources used by this frontend

####show-detail-sources
* Location: Commandline
* Commandline: `--show-detail-sources`  

List all sources used by this frontend with detail pages

####show-logo-sources
* Location: Commandline  
* Commandline: `--show-logo-sources`  

List all logo sources for this frontend

####log_level
* Location: Global  
* Values: (integer) 0-511
* Default: 175

This is the sum of one or more of the following values:
* 0 Nothing (use quiet mode to turns off screen output, but keep a log)
* 1 include Errors and Warnings
* 2 include page fetches
* 4 include (merge) summaries
* 8 include detail fetches and ttvdb lookups to the screen
* 16 include detail fetches and ttvdb lookups to the log
* 32 include matchlogging (see [[match_log_level|configuration#match_log_level]])
* 64 Title renames and other title manipulations according to the tables in tv_grab_xx_py.set
* 128 ttvdb failures
* 256 DataTreeGrab warnings

####match_log_level
* Location: Global  
* Values: (integer) 0-15
* Default: 11

What to log about the merging process and it is the sum of one or more of the following values. Only relevant if [[log_level|configuration#log_level]] 32 is set:
* 0 = Log Nothing (just the above summary if selected)
* 1 = log not matched programs that are added
* 2 = log left over programs that are not added
* 4 = Log matches
* 8 = Log group slots

####mail_log
* Location: Global  
* Values: boolean  
* Default: False

Mail your log using the below settings. It does not support ssl/starttls or authentication as it is meant to be used with your own local linux mail system. When you the first time set this option, you best first test it in a console as any errors do not show in the log which then already is closed.

####mailserver
* Location: Global  
* Values: string
* Default: localhost

The dns-name for your mailserver.

####mailport
* Location: Global  
* Values: Integer
* Default: 25

The port your mailserver is listening.

####mail_log_address
* Location: Global  
* Values: string
* Default: postmaster

The mail-address to send the log to.

####quiet
* Location: Commandline, Global  
* Commandline: `--quiet, -q`  
* Values: boolean
* Default: False

Whether to send any logging to the screen

####configure
* Location: Commandline  
* Commandline: `--configure, -c`  

Fetch the channel information for all the sources and create a configuration file. If it allready exists use the there found settings and rename the old one to `*.old`. The default name is `~/.xmltv/tv_grab_xx_py.conf` but you can specify a different file and location with the [[--config_file|configuration#config_file]] option.  
Use this option also to update your lineup when in your log changes are announced. **Existing settings are always kept!**  
If you run [[--configure|configuration#configure]] as root without giving a filename, the new configuration is placed in `/etc/tvgrabpyAPI` and will be used as a default if a configuration in the users `~/.xmltv` directory does not exist. The log however will be placed in `~/.xmltv`. Running in normal fetching mode as root will fail!

####group_active_channels
* Location: Commandline, Global  
* Commandline: `--group_active_channels`  
* Values: boolean
* Default: False

As a commandline option only relevant together with [[--configure|configuration#configure]] and on updating an existing configuration file. You can also set it to True in your configuration, the commandline option then has no longer any effect. The commandline option will not change the value in your configuration.  
Place all active channels at the top of the `[Channels]` section in a separate group.

####config_file
* Location: Commandline  
* Commandline: `--config-file`  
* Values: Path and filename
* Default: `~/.xmltv/tv_grab_xx_py.conf`

The configuration file to use. This name (and location) is also used for the log-file but with `.log` appended in stead of the default: `~/.xmltv/tv_grab_xx_py.log`. (replace xx with the language/country short in the name of your grabber).  
If there are insufficient rights or the file does not exist a fatal error will follow, but not after first checkking if a default configuration in `/etc/tvgrabpyAPI` can be found and opened.

####save_options
* Location: Commandline  
* Commandline: `--save-options, -O`  

Save the current set commandline options to the configuration file.

####always_use_json
* Location: Global  
* Values: boolean
* Default: True
prime_source
Many settings are set in the grabber and source JSON files downloaded from internet and kept up-to-date there. Some of these settings you can change in your configuration file, but would get reset on running [[--configure|configuration#configure]]. Setting this value in your configuration to False prevents this. The effected settings are [[prime_source|configuration#prime_source]], the channelgroup, the channelname and the channellogo.



