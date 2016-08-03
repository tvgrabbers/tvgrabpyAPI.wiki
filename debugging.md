##Debugging

###InfoFiles

tv_grab_py_APY has a class to collect debugging information for the develloper called `InfoFiles`. Its functionality is activated by adding to your configuration file:
```
write_info_files = True
```
It creates some extra output and can mail you some data. To get mail you have to set up the log_file mailing, adapting the `mail_log_address`, `mailserver ` and `mailport `, and add the extra `mail_info_address`. If you do not define this address `mail_log_address` is used:
```
mail_log = True
mail_log_address = postmaster
mailserver = localhost
mailport = 25
mail_info_address = <your mailaddress>
```
The extra files created on every run in ~/.xmltv/ are (the 3 was added to the names to distinguish from the old tv_grab_nl_py InfoFiles):
* fetched-programs3:  
A per channel and source overview of collected programmes and the on every merge resulting list. Any item recognized as a groupslot or a gap is preceded by a `#`. Any item retrieved from the cash is preceded by a `*`.
* xml_output3:  
The normal XMLTV output.
* detail_output3:  
Cumulative data on several data collecting and manipulation processes, including funcid 201 data 
* raw_output3:  
Used by me to collect raw data on deep debugging. Should normally always be empty.
 
The mail-messages are, replacing `Tv_grab_nl_py` with the name of your grabber as set in your frontend:
* Tv_grab_nl_py lineup changes:  
A list of lineup changes consisting of:
  * New channelids reported by the source, but not defined in [[source_channels|grabber_datafile#-source_channels]]
  * Removed channelids defined in [[source_channels|grabber_datafile#-source_channels]] but not reported by the source
  * Empty channelids mentioned in [[empty_channels|sourcefile#-empty_channels]] but no longer reported by the source.
* Tv_grab_nl_py url failures:  
A list of failed urls with an error added, these are only URL, HTTP and time-out failures.

###Blocking the download of the datafiles

If you add:
```
self.only_local_sourcefiles = True
```
to your frontend after the line:
```
tvgrabpyAPI.Configure.__init__(self)
```
Downloading the datafiles will not be attempted. Only locally in` ~/.xmltv/sources` and in `/var/lib/tvgrabpyAPI` will be looked.

### Testing the data-files
Since release [beta-1.0.1-p20160802](https://github.com/tvgrabbers/tvgrabpyAPI/releases/tag/beta-1.0.1-p20160802) there is a script: `tv_grab_test_json.py` in the package that can verify either a [[grabber_datafile|grabber_datafile]] or a [[sourcefile|sourcefile]]. It takes the name, including the path to the file, as an option and uses a data-file `tv_grab_keys.json` it retrieves on startup together with `tv_grab_API.json`. It uses functionality from both this API and from DataTreeGrab. It Does the following:
* It tries to load the json file identifying it as a [[grabber_datafile|grabber_datafile]], a [[sourcefile|sourcefile]] or an unknown json-file. On failure the output from the json module is shown, which most of the time gives you a line and column number.
* It verifies the presence of possible root-keys (dividing them into "required", "sugested" and "optional") and checks as far as possibly on the used syntax and reports to the screen. As it uses the logging module in the API, output to a file is forthcoming. It also reports on unknown keys.  

**It as jet does not check the [data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def), except for reporting on which were found.** Also in the future selection of a [[sourcefile|sourcefile]] through a [[grabber_datafile|grabber_datafile]] will be added. This way testing of their interaction will become possible.

### Coming in the near future
* Extension of the functionality of the `tv_grab_test_json.py` script.
* A better version of tv_grab_test_sourcefile.py. At present it is difficult to explain as it is mostly ad-hoc. It will in the future be runnable through command-line options. It uses a set of debug parameters as explained in DataTreeGrab that in part are still experimental.
* A graphical GTK program to add and update the language files.

### Coming in the further future
An integrated graphical frontend for testing and viewing output. The basic framework is there in the API, but it will take a longer effort to implement.