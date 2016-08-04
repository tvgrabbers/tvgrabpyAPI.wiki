#Creating a source file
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

##The basics
#####example.com
In all examples we use "example.com" as the base url, replace it with your own.  

You can use `tv_grab_test_json.py source-example.com.json` to test the syntax. At present (version 1.0.1) it does not test the [data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def).

###The root keywords
When first setting up a source file we start with:  
```
{"file-name":"source-example.com",
	"description":[
		"This is the datafile on how to get the program-data of this site",
		"Do not change this file as it will get overwritten on any update",
		"If you thing it needs adjusting open an issue on https://github.com/tvgrabbers/tvgrabpyAPI/"],
	"name":"example.com",
	"language":"nl",
	"site-timezone":"Europe/Amsterdam",
	"version":0,
	"api-version":[1,0,1],
    "channels":{},
    "base": {},
	"no_genric_matching":[],
	"empty_channels":[],
	"cattrans":{},
	"rating":{}}
```
saving it as `source-example.com.json`. Adapt [["example.com"|creating_a_sourcefile#examplecom]], [["language"|sourcefile#-language]] and [["site-timezone"|sourcefile#-site-timezone]] to the values for this site. For instance [["site-timezone"|sourcefile#-site-timezone]] will often be the one of your area, but some sources, especially JSON, use UTC timings. All other values we add or fill later.

###The "**channels**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)
  
###The "**base**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)

##Extras 

###The "**base-channels**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)

###Detail pages

###Creating a virtual source

