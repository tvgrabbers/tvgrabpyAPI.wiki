##Creating a source file
Goto the [[sourcefile syntax|sourcefile]]
Goto the [tv_grab_API.json](https://github.com/tvgrabbers/sourcematching/blob/master/tv_grab_API.json) file  
Goto the [DataTreeGrab pages](https://github.com/tvgrabbers/DataTree/wiki)  
Goto the [DataTreeGrab data_def language page](https://github.com/tvgrabbers/DataTree/wiki/data_def_language)  
Goto  the [data_def language URL extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-url-extension)  
Goto  the [data_def language Link extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-link-extension)  
Goto the [DataTreeGrab Glossary](https://github.com/tvgrabbers/DataTree/wiki/Glossary)  
Goto the [DataTreeGrab Examples](https://github.com/tvgrabbers/DataTree/wiki/examples)  
Goto the [xmltv.dtd](http://xmltv.cvs.sourceforge.net/viewvc/xmltv/xmltv/xmltv.dtd)  

A source file is a JSON dict consisting of several values used by tv_grab_py_API to identify and set-up the source and several [DataTreeGrab data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) defining how and what to fetch from that source. Tv_grab_py_API itself merges this data from the several source into one programme-listing and creates the xmltv outputfile.  
When creating a new **sourcefile** for a new grabber you should first create a [[graber datafile|creating_a_grabber_datafile]] or at least the basics, as data in there is used and defines some of the possible settings. If you are creating it for an existing grabber, keep that  handy.
First add the needed [[root keywords|sourcefile#the-root-keywords]] continuing with first a "**channels**" data_def and next a "**base**" data_def.
  
