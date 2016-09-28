#Creating a source file
* [[The basics|creating_a_sourcefile#the-basics]]
  * [[The root keywords|creating_a_sourcefile#the-root-keywords]]
  * [[The "channels" data_def|creating_a_sourcefile#the-channels-data_def]]
    * [[The URL|creating_a_sourcefile#the-url]]
    * [[The init-path|creating_a_sourcefile#the-init-path]]
    * [[The key-path|creating_a_sourcefile#the-key-path]]
    * [[The extracted values|creating_a_sourcefile#the-extracted-values]]
    * [[The value_defs|creating_a_sourcefile#the-value_defs]]
  * [[The "base" data_def|creating_a_sourcefile#the-base-data_def]]
    * [[The URL|creating_a_sourcefile#the-url-1]]
* [[Integrating the source into the graber datafile|creating_a_sourcefile#integrating-the-source-into-the-graber-datafile]]
  * [[Channel Names|creating_a_sourcefile#channel-names]]
  * [[Empty Channels|creating_a_sourcefile#empty-channels]]
* [[Extras|creating_a_sourcefile#extras]]
  * [[The "base-channels" data_def|creating_a_sourcefile#the-base-channels-data_def]]
  * [[Detail pages|creating_a_sourcefile#detail-pages]]
  * [[Cattrans|creating_a_sourcefile#cattrans]]
  * [[Rating|creating_a_sourcefile#rating]]
  * [[Creating a virtual source|creating_a_sourcefile#creating-a-virtual-source]]
  * [[|creating_a_sourcefile#]]

**Links:**  
Go to the [[sourcefile syntax|sourcefile]]  
Go to the [tv_grab_API.json](https://github.com/tvgrabbers/sourcematching/blob/master/tv_grab_API.json) file  
Go to the [DataTreeGrab pages](https://github.com/tvgrabbers/DataTree/wiki)  
Go to the [DataTreeGrab data_def language page](https://github.com/tvgrabbers/DataTree/wiki/data_def_language)  
Go to  the [data_def language URL extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-url-extension)  
Goto  the [data_def language Link extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-link-extension)  
Go to the [DataTreeGrab Glossary](https://github.com/tvgrabbers/DataTree/wiki/Glossary)  
Go to the [DataTreeGrab Examples](https://github.com/tvgrabbers/DataTree/wiki/examples)  
Go to the [xmltv.dtd](http://xmltv.cvs.sourceforge.net/viewvc/xmltv/xmltv/xmltv.dtd)  

A source file is a JSON dict consisting of several values used by tv_grab_py_API to identify and set-up the source and several [DataTreeGrab data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) defining how and what to fetch from that source. Tv_grab_py_API itself merges this data from the several source into one programme-listing and creates the xmltv outputfile.  
When creating a new **sourcefile** for a new grabber you should first create a basic [[grabber datafile|creating_a_grabber_datafile]] , as data in there is used and defines some of the possible settings. If you are creating it for an existing grabber, keep that handy.  

#####example.com
In all examples we use "example.com" as the base url, with a filename "source-example.com.json" Replace it with your own.  

##The basics
You can use `./tv_grab_test_json.py source-example.com.json` to test the syntax. It first will test for json errors like a missing comma or so. Next it will try to recognize all the keywords and check on values and keywords being of the right type. It also will check for instance if a used sourceid is defined under the `sources`keyword. Keywords are seperated in required, sugested and optional and on whether they have a default value. By default any optional keys not present are not listed in the report. In many situations several syntaxes are possible, if a valid syntax is found, this also by default is not listed. If you want to get a full report, add after the filename a second option `-1` and, as this full report can be quite long, pipe it to a file like: `./tv_grab_test_json.py source-example.com.json -1 > testreport.txt`.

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
  
If the source does not supply channel data, we'll have to add them here in the format normally returned by this [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) like:
```
	"channels":{
		"url":null,
		"data":{
			"RTL4": {"name": "RTL 4", "group": 1, "icon": "logo_rtl4_med_dark.png", "icongrp": 3},
			"RTL5": {"name": "RTL 5", "group": 1, "icon": "logo_rtl5.png", "icongrp": 3},
			"RTL7": {"name": "RTL 7", "group": 1, "icon": "logo_rtl7_trans.png", "icongrp": 3},
			"RTL8": {"name": "RTL 8", "group": 1, "icon": "logo_rtl8.png", "icongrp": 3},
			"RTLZ": {"name": "RTL Z", "group": 1, "icon": "logo_rtlz.png", "icongrp": 3},
			"RTLL": {"name": "RTL Lounge", "group": 7, "icon": "logo_rtllounge.png", "icongrp": 3},
			"RTCR": {"name": "RTL Crime", "group": 7, "icon": "logo_rtlcrime.png", "icongrp": 3},
			"RTLT": {"name": "RTL Telekids", "group": 7, "icon": "logo_telekids.png", "icongrp": 3}}},
```
####The URL
- location: The root of the [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)  
Else we start setting up the URL data like:
```
"url":["http://www.tvgids.tv/zenders/"],
"data-format":"text/html",
"encoding":"utf-8",
"accept-header":null,
"url-type":0,
"url-data":{},
```
or
```
"url":["http://services.vrt.be/channel/s"],
"data-format":"application/json",
"encoding":"utf-8",
"accept-header":"application/vnd.channel.vrt.be.channels_1.1+json",
"url-type": 0,
"url-data":{},
```
Here [[url-type|sourcefile#-url-type]] and [url-data](https://github.com/tvgrabbers/DataTree/wiki/Glossary#url-data) and in the first example [accept-header](https://github.com/tvgrabbers/DataTree/wiki/Glossary#accept-header) can be left out as they provide the default values. If you need to supply more header data then just the [accept-header](https://github.com/tvgrabbers/DataTree/wiki/Glossary#accept-header), you can use [url-header](https://github.com/tvgrabbers/DataTree/wiki/Glossary#url-header) instead. It accepts a dict of name/value pairs. So:  
```
"url-header":{"accept":"application/vnd.channel.vrt.be.channels_1.1+json"}
```  
would do the same in above example. Do not add a "User-Agent" to the header data as it is automatically added at random from the list supplied in [tv_grab_API.json](https://github.com/tvgrabbers/sourcematching/blob/master/tv_grab_API.json).  
If you do not set the [encoding](https://github.com/tvgrabbers/DataTree/wiki/Glossary#encoding) we'll try to extract it from the returned page-header or html-header, but if you know you better set it.

####The init-path
- location: `data/init-path` 

####The key-path
- location: `data/key-path` or `data/iter/key-path`

####The extracted values
- location: `data/values` or `data/iter/values`

####The value_defs
- location: `values` 

###The "**base**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)
Here we only handle setting it up with the mandatory [["return values"|sourcefile#base]]: "prog_ID", "start-time", "stop-time", "channelid" and "name". Further detail return values are added the same as for the [[detail pages|creating_a_sourcefile#detail-pages]].  
Before continuing you need the following information:
* The syntax used for the URLs. This involves several things:
  * does it fetch evey channel separate, in group-pages, all together or can you supply a list of channels to fetch?
  * does it fetch every day separate, a set number of days starting from the requested day, a full week surrounding the requested day, all the days you want in one or a set number of programmes?  
Sometimes you have several options. Splitting it in more pages can make the total time needed for a run longer, but not always. On the other side splitting it up in more pages reduces the chance and the effect of failures. Also fetching more then one day in one is mostly only used the first time. Consecutive runs only fetch the current day and any unknown days, most times being one or none.
  * How do you supply the data needed to define the request. Is it part of the URL or is it post-data (in the browser supplied after a "?" separated by "&")?
  * Does it need any header-data, for instance to set the return data to be JSON through an accept-header like "application/json"?
  * What is the format to set the requested day(s). The [data_def language URL extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-url-extension) date formatting functions 11 and 14 know several formats like a date string, a simple offset or a timestamp. You basically set it through the [url-date-type](https://github.com/tvgrabbers/DataTree/wiki/Glossary#url-date-type) keyword. Depending on its setting you may have to supply extra keywords.
* For how many days ahead can this source supply programme data? The maximum value is 14 days. You set it in through the [["max days"|sourcefile#-max-days]] keyword in the root of the [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def).

####The URL
- location: The root of the [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)  

##Integrating the source into the [[graber datafile|grabber_datafile]]
You start by adding a record to the [["sources"|grabber_datafile#-sources]] dict in the [[grabber_datafile|grabber_datafile]] giving the source a sourceid. The sourceid must be an unique integer larger then `0` If you are not adding to an existing grabber or you have not jet created a [[grabber_datafile|creating_a_grabber_datafile]] you should do now:
```
	"sources":{
    ...
		"3":{
			"json file":"source-example.com",
			"version":0,
    ...
```
If the url to download the file is different then the one set in [["source-url"|grabber_datafile#-source-url]], you can add a "json_url" to the record.  
Next you add the channels to [["source_channels"|grabber_datafile#-source_channels]] making it possible to link them to the channels from other sources:
```
	"source_channels":{
    ...
		"3":{"3-1": "1",
			"3-2": "2",
			"1-nickelodeon": "89",
    ...
```
The main-key is the sourceid you defined under [["sources"|grabber_datafile#-sources]]. The values in the contained dict are the "channelids" from this source with the keys being the chanid and normally also the xmltvid. If not defined here the chanid will default to the sourceid and the channelid concatenated with a hiven in between. By using a chanid from another source you link those channels from the two sources.  
By adding the sourceid to [["active_sources"|grabber_datafile#-active_sources]] you activate the source. You should also add the sourceid to [["prime_source_order"|grabber_datafile#-prime_source_order]] and [["sourceid_order"|grabber_datafile#-sourceid_order]]. If missing in those last two the sourceid will be added automatically to the end. If missing in [["sources"|grabber_datafile#-sources]] or [["active_sources"|grabber_datafile#-active_sources]] it is removed from all others, deactivating the source.  

###Channel Names

###Empty Channels

###Prime Source

###Channel Grouping

###Channel Logos

##Extras 

###The "**base-channels**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)

###Detail pages

###Cattrans

###Rating

###Creating a virtual source
A virtual sourcefile is a simplified sourcefile that allows you to combine channel listings from two or more separate channels that share a common 'frequency' at separate times. If already a listing exists for that combination you do not need a virtual channel. You can simply combine extra listings into the existing one. Aside from this sourcefile the details about the combining are set in the [[graber datafile|creating_a_grabber_datafile]] through the [[combined_channels|grabber_datafile#-combined_channels]] and [[combined_channels-tz|grabber_datafile#-combined_channels-tz]] keywords.  
Use something like:

```
{"file-name":"source-virtual.nl",
	"description":[
		"This is the datafile on how to get the program-data of this site",
		"Do not change this file as it will get overwritten on any update",
		"If you thing it needs adjusting open an issue on https://github.com/tvgrabbers/tvgrabpyAPI/"],
    "name":"virtual.nl",
	"is_virtual": true,
    "language":"nl",
    "version":0,
    "api-version":[1,0,1],
    "detail_processor":false,
    "channels":{
        "url":null,
        "data":{
			"cartoonsat": {"name": "Cartoon Network (satelliet)", "group": 7, "icon": "cartoon_network.png", "icongrp": 4},
			"disneyxdsat": {"name": "Disney XD (TV Vlaanderen)", "group": 9, "icon": "disney_xd_v2.png", "icongrp": 4},
			"kzoomkanaalz": {"name": "vtmKzoom/KanaalZ", "group": 9},
			"npopolitiekbest": {"name": "NPO Politiek/Best", "group": 1},
			"omroepbrabantsat": {"name": "Omroep Brabant (satelliet)", "group": 6, "icon": "omroep_brabant.png", "icongrp": 4},
			"veronicadxd": {"name": "Veronica / Disney XD (virtual)", "group": 1, "icon": "veronica_disney_xd2.png", "icongrp": 4}}}}
```
but replace the "nl" part in "file-name" and "name" with the short used to name your frontend (so for frontend tv_grab_de.py with grabber-datafile tv_grab_de.json it becomes source-virtual.de and virtual.de) and replace the channels under "channels/data" with your own.  
Next add them to your [[graber datafile|creating_a_grabber_datafile]] (in the example using 11 as sourceid for the virtual source) like:
```
	"sources":{
    ...
		"11":{
			"json file":"source-virtual.nl",
			"version":0,
			"cattrans type":null,
			"cattransid":null}},
    ...
	"source_channels":{
    ...
		"11":{"11-cartoonsat": "cartoonsat",
			"11-disneyxdsat": "disneyxdsat",
			"11-kzoomkanaalz": "kzoomkanaalz",
			"11-npopolitiekbest": "npopolitiekbest",
			"11-omroepbrabantsat": "omroepbrabantsat",
			"11-veronicadxd": "veronicadxd"},
    ...
	"combined_channels":{
		"--description--":["This is a dict of channel combinations. If the combination exists on one of the sources,",
			"that source suplies the chanid, else a virtual chanid is created",
			"every definition is a list of channels to be merged into this chanid",
			"It at least contains a chanid, but can also be a dict with next to the chanid a start and end time",
			"If in a definition any times are provided the following rules apply!",
			"For these times the above 'combined-channels-tz' timezone must be used!",
			"If start or end time is invalid, it is removed. Next missing start/end times will get replaced by 0:00/24:00",
			"If the children do overlap, end times will get truncated! So if they align you can leave out end times,",
			"but partially leaving out start times will probably result in a cuckoo pushing the other(s) out!",
			"If you want a child to fill-up certain slots, you can add a slots keyword followed by a list of names"],
		"11-cartoonsat": [
			{"chanid": "0-21", "start": "6:00", "end": "21:00"}],
		"11-disneyxdsat": [
			{"chanid": "0-311", "start": "4:00", "end": "18:00"}],
		"11-omroepbrabantsat": [
			{"chanid": "0-114", "start": "6:00", "end": "0:00"}],
		"11-kzoomkanaalz": [
			{"chanid": "1-vtmkzoom", "start": "6:00", "end": "20:00"},
			{"chanid": "1-kanaalz", "start": "20:00", "end": "0:00"}],
		"11-npopolitiekbest": [
			{"chanid": "1-politiek-24", "start": "6:00", "end": "18:00"}, 
			{"chanid": "0-316", "start": "18:00", "end": "6:00"}],
		"11-veronicadxd": [
			{"chanid": "0-34", "start": "18:00", "end": "4:00"},
			{"chanid": "0-311", "start": "4:00", "end": "18:00"}],
		"1-veronica": [
			{"chanid": "0-34", "start": "18:00", "end": "4:00"}, 
			{"chanid": "0-311", "start": "4:00", "end": "18:00", "slots": ["disney xd"]}],
		"1-ketnet-canvas-2": ["8-ketnet", "8-eenplus"],
		"1-nickelodeon": ["0-467"],
		"5-24443943080": ["0-301", "1-cbeebies"]},
```
Here you see two alternatives for combining "0-34" (Veronica) and  "0-311" (Disney XD). The first creates a virtual channel and adds the separate listings to it. The second one starts with an existing combined listing on source 1 and then merges the two separate listings into it. The disadvantage of the second one is that by default "1-veronica" is prime-source, so if the separate listings supply better data it might get overruled by the data from "1-veronica".  
Don't forget to add the sourceid to [["active_sources"|grabber_datafile#-active_sources]], [["prime_source_order"|grabber_datafile#-prime_source_order]] and [["sourceid_order"|grabber_datafile#-sourceid_order]].
