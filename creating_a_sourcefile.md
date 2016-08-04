#Creating a source file
* [[The basics|creating_a_sourcefile#the-basics]]
  * [[The root keywords|creating_a_sourcefile#the-root-keywords]]
  * [[The "channels" data_def|creating_a_sourcefile#the-channels-data_def]]
  * [[The "base" data_def|creating_a_sourcefile#the-base-data_def]]
* [[Integrating the source into the graber datafile|creating_a_sourcefile#integrating-the-source-into-the-graber-datafile]]
* [[Extras|creating_a_sourcefile#extras]]
  * [[The "base-channels" data_def|creating_a_sourcefile#the-base-channels-data_def]]
  * [[Detail pages|creating_a_sourcefile#detail-pages]]
  * [[Creating a virtual source|creating_a_sourcefile#creating-a-virtual-source]]
  * [[|creating_a_sourcefile#]]

**Links:**  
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

#####example.com
In all examples we use "example.com" as the base url, replace it with your own.  

##The basics
You can use `tv_grab_test_json.py source-example.com.json` to test the syntax. At present (version 1.0.1) it does not test the [data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def).

###The root keywords
We here set:
* The base url, e.g. [["example.com"|creating_a_sourcefile#examplecom]]
* The language used by the source for text items like [["description"|sourcefile#description]] and [["programme title"|sourcefile#name]]
* The time-zone used for the [["start"|sourcefile#start-time]] and [["stop-time"|sourcefile#stop-time]] of the programmes  
* The name of the source-file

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
saving it as `source-example.com.json`. Adapt [["example.com"|creating_a_sourcefile#examplecom]], [["language"|sourcefile#-language]] and [["site-timezone"|sourcefile#-site-timezone]] to the values for this site. For instance [["site-timezone"|sourcefile#-site-timezone]] will often be the one for your area, but some sources, especially JSON, use UTC timings. All other [[root keywords|sourcefile#the-root-keywords]] we add or fill later.

###The "**channels**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)
Before continuing you need the following information:
* Is there a page that supplies this info or must we here add a dict supplying the supported channels?
* The syntax used for the URLs? This involves several things:
  * How do you supply the data needed to define the request. Is it part of the URL or is it post-data (in the browser supplied after a "?" separated by "&")?
  * Does it need any header-data, for instance to set the return data to be JSON through an accept-header like "application/json"?
  
###The "**base**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)
Here we only handle setting it up with the mandatory [["return values"|sourcefile#base]]: "prog_ID", "start-time", "stop-time", "channelid" and "name". Further detail return values are added the same as for the [[detail pages|creating_a_sourcefile#detail-pages]].  
Before continuing you need the following information:
* The syntax used for the URLs. This involves several things:
  * does it fetch evey channel separate, in grouppages, all together or can you supply a list of channels to fetch?
  * does it fetch every day separate, a set number of days starting from the requested day, a full week surounding the requested day, all the days you want in one or a set number of programmes?  
Sometimes you have several options. Splitting it in more pages can make the total time needed for a run longer, but not always. On the other side splitting it up in more pages reduces the chance and the effect of failures. Also fetching more then one day in one is mostly only used the first time. Consecutive runs only fetch the current day and any unknown days, most times being one or none.
  * How do you supply the data needed to define the request. Is it part of the URL or is it post-data (in the browser supplied after a "?" separated by "&")?
  * Does it need any header-data, for instance to set the return data to be JSON through an accept-header like "application/json"?
  * What is the format to set the requested day(s). The [data_def language URL extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-url-extension) date formating functions 11 and 14 know several formats like a date string, a simple offset or a timestamp. You basicly set it through the [url-date-type](https://github.com/tvgrabbers/DataTree/wiki/Glossary#url-date-type) keyword. Depending on its setting you may have to supply extra keywords.
* For how many days ahead can this source supply programme data? The maximum value is 14 days. You set it in through the [["max days"|sourcefile#-max-days]] keyword in the root of the [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def).

##Integrating the source into the [[graber datafile|grabber_datafile]]

##Extras 

###The "**base-channels**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)

###Detail pages

###Creating a virtual source

