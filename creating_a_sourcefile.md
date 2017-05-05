# Creating a source file
* [[Some names|creating_a_sourcefile#some-namess]]
* [[The basics|creating_a_sourcefile#the-basics]]
  * [[The root keywords|creating_a_sourcefile#the-root-keywords]]
  * [[The "channels" data_def|creating_a_sourcefile#the-channels-data_def]]
    * [[The URL|creating_a_sourcefile#the-url]]
    * [[The init-path|creating_a_sourcefile#the-init-path]]
    * [[The key-path|creating_a_sourcefile#the-key-path]]
    * [[The extracted values|creating_a_sourcefile#the-extracted-values]]
    * [[Optional keywords in data|creating_a_sourcefile#optional-keywords-in-data]]
    * [[Optional keywords in the root of "channels"|creating_a_sourcefile#optional-keywords-in-the-root-of-channels]]
    * [[The value_defs|creating_a_sourcefile#the-value_defs]]
  * [[Testing and integrating the Sourcefile|creating_a_sourcefile#testing-and-integrating-the-sourcefile]]
  * [[The "base" data_def|creating_a_sourcefile#the-base-data_def]]
	* [[The URL|creating_a_sourcefile#the-url-1]]
    * [[The data_def|creating_a_sourcefile#the-data_def]]
* [[Extras|creating_a_sourcefile#extras]]
  * [[Empty Channels|creating_a_sourcefile#empty-channels]]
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

## Some names
##### example.com
In all examples we use "example.com" as the base url, with a filename "source-example.com.json" Replace it with your own.
##### sourceid
A unique integer identifying the source. It is defined in your [[grabber datafile|creating_a_grabber_datafile]] under the [["sources"|grabber_datafile#-sources]] keyword.
##### channelid
A for the source unique string identifying a channel on that source. Normally they are extracted from the source.
##### chanid
A for the grabber unique string identifying a channel for the grabber. Channelids are linked to a chanid under the [["source_channels"|grabber_datafile#-source_channels]] keyword in your [[grabber datafile|creating_a_grabber_datafile]]. If not defined for a channelid it will default to the sourceid and the channelid concatenated with a hyven. It is the basis of the xmltvid  
##### logoid
The commom part of a logo URL is stored under [["logo_provider"|grabber_datafile#-logo_provider]] keword assigning it an id. In `tv_grabAPI.json` a list is present, but you can also add logo providers in your grabber datafile. You should use id starting at "100".

## The basics

### The root keywords
We here set:
* The base url, e.g. [["example.com"|creating_a_sourcefile#examplecom]]
* The language used by the source for text items like [["description"|sourcefile#description]] and [["programme title"|sourcefile#name]]
* The time-zone used by this source for the [["start"|sourcefile#start-time]] and [["stop-time"|sourcefile#stop-time]] of the programmes  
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
	"api-version":[1,0,3],
    "channels":{},
    "base": {},
	"no_genric_matching":[],
	"empty_channels":[],
	"cattrans":{},
	"rating":{}}
```
saving it as `source-example.com.json`. Adapt [["example.com"|creating_a_sourcefile#examplecom]], [["language"|sourcefile#-language]] and [["site-timezone"|sourcefile#-site-timezone]] to the values for this site. For instance [["site-timezone"|sourcefile#-site-timezone]] will often be the one for your area, but some sources, especially JSON, use UTC timings. All other [[root keywords|sourcefile#the-root-keywords]] we add or fill later.

### The "**channels**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)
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
#### The URL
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

You can test the url and output of your new sourcefile with [[`tv_grab_test_source.py --grabber-name tv_grab_xx --test-modus channels --source-id 1`|debugging#testing-the-sourcefiles-and-their-output]]. However you then first will need to assign the source a unique sourceid in your grabber datafile like:
```
	"sources":{
    ...
		"1":{
			"json file":"source-example.com",
			"version":0,
    ...
```
At this stage you will find after running the above command the used url values and, if succesfully imported, the page in the `datatree.txt` file in your report directory. You can use this datatree to create the next sections. Once they are (partially) in place you can find how this tree was parsed in `dataparse.txt`.

#### The init-path
- location: `data/init-path`  

This one is optional and for JSON pages most times of no use. It is the first part of the data retrieval path common to all, like:
```
"data":{
	"init-path":[
		{"tag":"html"},
		{"tag":"body"},
		{"tag":"div", "attrs":{"id":"page"}},
		{"tag":"div", "attrs":{"id":"main"}},
		{"tag":"div", "attrs":{"id":"content"}},
		{"tag":"div", "attrs":{"id":"tvprograms-main"}}
		],
```
See the [DataTreeGrab data_def language page](https://github.com/tvgrabbers/DataTree/wiki/data_def_language) on the syntax.  
Do not overdefine the nodes and try not to use attributes containing layout, as those often are the first to change. If a node has for instance two "div" child tags, but only one of them contains the following child, you do not need to further define it. If the "init-path" results in more then one node, only the first is used! If you want to select on the presence of an attribute but do not care about its value, use null: `"attrs":{"id":null}`

#### The key-path
- location: `data/key-path` or `data/iter/key-path`  

Every channel named on the pages has several values, like a name, a URL and a logo. Point this path to one of these values and define in the last node_def how that value should be retrieved. These will be "varid" `0` for every channel. Start the path where the init-path stopped.  
The following key-path points to the name of the channel that next is transformed to the channelid which next is stored as [link 1](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#about-values) to be used to retrieve in the next section the matching logo.
```
	"key-path":[
		{"tag":"div", "attrs":{"id":"tvprograms"}},
		{"tag":"div", "attrs":{"id":"program-header-top"}},
		{"tag":"div", "attrs":{"id":"program-headers"}},
		{"tag":"div", "attrs":{"id":"channels-select"}},
		{"tag":"select"},
		{"tag":"option", "attrs":{"value":{"not":["all"]}}},
		{"attr":"value", "ascii-replace":["ss","s", "[-!?(), ]"], "link":1}
		],
```
Here you see an example of a negative attribute selection `{"tag":"option", "attrs":{"value":{"not":["all"]}}}`. Select a tag named "option" with an attribute "value", but exclude it if that attribute has a value of "all".  
Another negative selection is: `{"tag":"option", "notattrs":{"value":["all"]}}`. This has a slightly different meaning: Select a tag named "option", but exclude it if it has an attribute "value" with a value of "all". Else it does not matter if the attribute is present or not. You can contain more then one value in the list, but do not use an empty list as that means that nothing will qualify!  
Also notice that the last node_def only contains data retrieval and manipulation statments. We could have inluded it in the previous one like: `{"tag":"option", "attrs":{"value":{"not":["all"]}},"attr":"value", "ascii-replace":["ss","s", "[-!?(), ]"], "link":1}`, but this way it is more readable. If a [node selection statement](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#node-selection-statements) like "path", "tag", "tags" and "index" (or "path" , "key", "keys" and "index" in case of a JSON page) is missing, any data-retrieval is done on the current node. If there are any following node_defs those are next processed.

#### The extracted values
- location: `data/values` or `data/iter/values`  

```
	"values":[
		[{"select":"text"}],
		[{"path":"parent"},
			{"path":"parent"},
			{"path":"parent"},
			{"path":"parent"},
			{"path":"parent"},
			{"tag":"div", "attrs":{"id":"program-channels-list-main"}},
			{"tag":"div", "attrs":{"id":"program-channels-list"}},
			{"tag":"ul"},
			{"tag":"li"},
			{"tag":"div"},
			{"tag":"a"},
			{"tag":"img", "attrs":{"class": {"link":1}},"attr":"src"}]
			]},
```
Here first as "varid" `1` retrieve the channel name we in the key-path transformed to the channelid and next we walk way back down the tree and up into another part where we retrieve the logo as "varid" `2`, identifying it by the channelid (we stored previously as link 1) in the "class" attribute.

If you now run [[`tv_grab_test_source.py --grabber-name tv_grab_xx --test-modus channels --source-id 1`|debugging#testing-the-sourcefiles-and-their-output]] you will find the extracted values grouped by their key-value in the `rawdata.txt` file in your report directory. 

#### Optional keywords in data

If you have several sets of keys with each a different path, for instance the main channels with a big logo and a description and the others with just a link, you can contain several "key-path", "values" dicts in a "iter" list like:
```
"data":{
	"init-path":[{"tag":"html"}],
	"iter":[
		{"key-path":[...],
		"values":[...]},
		{"key-path":[...],
		"values":[...]}]},
"values":{...}
```

In case of a JSON page you can first sort any of the lists like:
```
	"sort":[{"path":["schedule"], "childkeys":["station","unixtime"]}],
```
for:
```
{
    "schedule": [
        {"abstract_key":"132237",
            "season_key":"351987",
            "episode_key":"352024",
            "station":"RTL4",
            "rerun":false,
            "unixtime":1454800860},
		...
}
```
Path is the path to the list to sort, childkeys are keys in the dicts in the list to sort on:

#### Optional keywords in the root of "channels"

In case of HTML you can use the "text_replace" keyword to correct any errors or to get rid of layout keywords that are sometimes used and other times not and that do disturb your search tree.
```
"text_replace":[
	["class=\"([-a-z]*?) theme-text\"", "class=\"\\g<1>\""]],
```
removes the "theme-text" word from any "class" attribute.

Sometimes HTML pages use illegal characters inside text fields. Quotes, and `<>` should be `&quot; &lt; &gt;`. With the "unquote_html" keyword you can define regexes to select and correct the culprits. Be carefull to not include any tags!
```
"unquote_html":[
	"<h6 class=\"title[-\\s\\w]*?\">\\n(.*?)\\n(?:span class=\"broadcaster\">.*?</span>)?.*?/h6>",
	"data-title=\"(.*?)\"\\s*data-episode-title=\"(.*?)\"\\s*data-description="],
```
The first one selects the text inside a "h6" tag (on a separate line) with a "class" attribute which value starts with "title" (optionally followed by hyphens, alfanumerical characters and/or space characters) and an optional "span" tag. The second one selects two consecutive attribute values.

#### The value_defs
- location: `values`  

Next we have to tell the program what the values are and we can do some further data-manipulation.  
```
"values":{
	"channelid":{"varid": 0},
	"name":{"funcid":0, "data":[{"varid": 1}]},
	"icon":{"funcid":101, "data":[{"varid": 2}]},
	"group":null,
	"HD":null},
```
Function '101' looks into the list of logo providers in `tv_grab_API.json` and in your grabberfile `tv_grab_xx.json' for anyone matching the start of the URL and returns the provider ID and the rest of the URL. If your page only gives a part of the URL you should first link it witht the rest like:
```
"icon":{"funcid":101, "data":[{"funcid":2, "data":["http://www.oorboekje.nl", {"varid": 3}]}]},
```

If you now run [[`tv_grab_test_source.py --grabber-name tv_grab_xx --test-modus channels --source-id 1`|debugging#testing-the-sourcefiles-and-their-output]] you will find the extracted data in the `output.txt` file in your report directory. Also you will find a lineup report in `lineup_changes.txt`.

### Testing and integrating the Sourcefile
You can use [[tv_grab_test_json.py source-example.com.json|debugging#testing-the-datafiles]] to test the syntax. It first will test for json errors like a missing comma or so. Next it will try to recognize all the keywords and check on values and keywords being of the right type. Keywords are seperated in required, sugested and optional and on whether they have a default value. By default any optional keys not present are not listed in the report. In many situations several syntaxes are possible, if a valid syntax is found, this also by default is not listed. If you want to get a full report, add after the filename a second option `-1` and, as this full report can be quite long, pipe it to a file like: `tv_grab_test_json.py source-example.com.json -1 > testreport.txt`. This test is also always performed by [[`tv_grab_test_source.py`|debugging#testing-the-sourcefiles-and-their-output]] before trying to import and parse the tree.

Now that you can extract a channellist for your source you can continue with [[integrating the source into the graber datafile|creating_a_grabber_datafile#integrating-a-source-into-the-graber-datafile]].

### The "**base**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)
Here we only handle setting it up with the mandatory [["return values"|sourcefile#base]]: "prog_ID", "start-time", "stop-time", "channelid" and "name". Further detail return values are added the same as for the [[detail pages|creating_a_sourcefile#detail-pages]]. Also we refere back to the more extensively handled [["channels" data_def|creating_a_sourcefile#the-channels-data_def]].  
Before continuing you need the following information:
* The syntax used for the URLs. This involves several things:
  * does it fetch evey channel separate, in group-pages, all together or can you supply a list of channels to fetch?
  * does it fetch every day separate, a set number of days starting from the requested day, a full week surrounding the requested day, all the days you want in one or a set number of programmes?  
Sometimes you have several options. Splitting it in more pages can make the total time needed for a run longer, but not always. On the other side splitting it up in more pages reduces the chance and the effect of failures. Also fetching more then one day in one is mostly only used the first time. Consecutive runs only fetch the current day and any unknown days, most times being one or none.
  * How do you supply the data needed to define the request. Is it part of the URL or is it post-data (in the browser supplied after a "?" separated by "&")?
  * Does it need any header-data, for instance to set the return data to be JSON through an accept-header like "application/json"?
  * What is the format to set the requested day(s). The [data_def language URL extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-url-extension) date formatting functions 11 and 14 know several formats like a date string, a simple offset or a timestamp. You basically set it through the [url-date-type](https://github.com/tvgrabbers/DataTree/wiki/Glossary#url-date-type) keyword. Depending on its setting you may have to supply extra keywords.
* For how many days ahead can this source supply programme data? The maximum value is 14 days. You set it through the [["max days"|sourcefile#-max-days]] keyword in the root of the [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def).

#### The URL
- location: The root of the [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)  

See also: [data_def URL functions](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#available-url-functions)  
Some examples grouped by [[url-type|sourcefile#-url-type]]. Of the not here described url-types 5 should work, but is not tested as we have not jet encountered a site needing it. The others (7, 10, 11, 14 and 15) are not jet implemented. We will look at it and the basics are in place, but as long as we do not have a site to test on...

* [[url-type|sourcefile#-url-type]] 1
```
	"base":{
		"url":["http://www.tvgids.tv/zenders/",["channel"], "/",11, "/"],
		"data-format":"text/html",
		"encoding":"utf-8",
		"accept-header":null,
		"url-type": 1,
		"url-data":{},
		"autoclose-tags":["meta", "link"],
```
This one is quite strait forward. A HTML-page with a page for each day and each channel, both set in the URL. `["channel"]` means insert the channelid. `11` means execute [URL function](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#available-url-functions) 11 and insert its result, which is a date value. As here we want the default format (an integer offset from today) no further settings are needed. Tags list in [autoclose-tags](https://github.com/tvgrabbers/DataTree/wiki/Glossary#autoclose-tags) are assumed to be self-closed even when the slash is missing.
```
	"base":{
		"url":["http://services.vrt.be/epg/schedules/", 11],
		"data-format":"application/json",
		"encoding":"utf-8",
		"accept-header":"application/vnd.epg.vrt.be.schedule_3.1+json",
		"url-type": 1,
		"url-data":{
			"channel_code":["channel"],
			"type":"day"},
		"url-date-format":"%Y%m%d",
```
This one is a little more complex. It is a JSON-page and the date is in the URL, but requested channelid is given as post-data. Also an accept header is needed to get JSON and not HTML. The date here is given as a string "%Y%m%d" returning a value like "20161020". [See here](https://docs.python.org/2/library/datetime.html#strftime-and-strptime-behavior) for the format codes.  
* The next ones are [[url-type|sourcefile#-url-type]] 2, meaning a page for every day with all available channels or as in the third one with all requested channels.
```
	"base":{
		"url":["http://www.vpro.nl/epg-embeddable/content/0.html"],
		"data-format":"text/html",
		"encoding":"utf-8",
		"accept-header":null,
		"url-type": 2,
		"url-data":{"day":11},
		"url-date-format": "%Y-%m-%d",
		"autoclose-tags":["meta", "link"],
		"enclose-with-html-tag":true,
```
Here we see another option `"enclose-with-html-tag":true,`. This page is an embedded page consisting of more than one tree lacking one enclossing tag. So we need to add one or only the first part will be seen.
```
	"base":{
		"url":["http://www.oorboekje.nl/program.php"],
		"data-format":"text/html",
		"encoding":null,
		"accept-header":null,
		"url-type": 2,
		"url-date-type": 2,
		"url-data":{"day":11},
		"url-weekdays":[1, 2, 3, 4, 5, 6, 7],
		"autoclose-tags":["meta", "link"],
```
Here we see a non-standard `"url-date-type": 2`, the default being `0`. Now function 11 returns a weekday number with Monday being `0`. As also a `"url-weekdays"` list (with exactly 7 values!) is present instead the coresponding value from that list is returned.
```
	"base":{
		"url":["http://www.tvgids.nl/json/lists/programs.php"],
		"data-format":"application/json",
		"encoding":"utf-8",
		"accept-header":null,
		"url-type": 2,
		"url-data":{
			"channels":["channels"],
			"day":11},
```
Here we see another available variable `["channels"]` being a comma seperated list off all requested channelids.
* Some sites don't put all channels in one page but in two or more. Here we use [[url-type|sourcefile#-url-type]] 3
```
	"base":{
		"url":["http://www.humo.be/api/epg/humosite/schedule/", ["channelgrp"], "/", 11, "/full"],
		"data-format":"application/json",
		"encoding":"utf-8",
		"accept-header":"",
		"url-type": 3,
		"url-data":{},
		"url-date-format":"%Y-%m-%d",
		"url-channel-groups": ["main","rest"],
```
The variable `["channelgrp"]` returns the group the requested channels are in. `"url-channel-groups"` lists the available groups.
* [[url-type|sourcefile#-url-type]]  6 we use for sites capable of returning all channels and all days in one.
```
	"base":{
		"url":["http://www.rtl.nl/system/s4m/tvguide/guide_for_one_day.xml"],
		"data-format":"application/json",
		"encoding":"utf-8",
		"accept-header":null,
		"url-type":6,
		"url-data":{
			"output": "json",
			"days_ahead":[11, "ahead"],
			"days_back": [11, "back"],
			"station": ["channels"]},
```
Here we see two more complex calls to [URL function](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#available-url-functions) 11. Functions can use two types of values: the ones given in your [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) like `"url-date-type": 2` that for every call are the same and variables supplied on every call like in `["channels"]` which in full would be `[0, "channels"]` or a call to the default [URL function](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#available-url-functions) 0 with the `"channels"` variable. A call to [URL function](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#available-url-functions) 11 would in full be `[11, "offset"]`, but since `"offset"` is the default variable to use here like [URL function](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#available-url-functions) 0 is the default function it can be ommitted. Here we use the variables `"ahead"` and `"back"`. Basically a function-call must be an integer or a list. If the first item in the list is not an integer, function 0 is assumed. Next to that most functions that need variables will have defaults to use. Any string value in the url list or the url-data dict will be used literally. The available variables for creating an URL are:
  * "channels": A comma separated list of the requested channelids
  * "channel":  A single requested channelid
  * "channelgrp": The channelgroup that is requested
  * "offset": The currently requested day as an integer relative to today (being 0)
  * "start": The day to start fetching as an integer relative to today. This is the offset given by the user.
  * "end": The day to stop fetching as an integer relative to today. This is the offset + days given by the user, with a maximum of 14 days.
  * "back": The negative value of "start"
  * "ahead":  "end" - 1
  
**(availability is dependent on the url-type!)**
* [[url-type|sourcefile#-url-type]]  9 is for sites returning a set number of days for every channel
```
	"base":{
		"url":["http://www.nieuwsblad.be/tv-gids/",["channel"], "/",11],
		"data-format":"text/html",
		"encoding":"utf-8",
		"accept-header":null,
		"url-type": 9,
		"url-data":{},
		"url-date-type":2,
		"url-date-range":6,
		"url-weekdays":["maandag", "dinsdag", "woensdag", "donderdag", "vrijdag", "zaterdag", "zondag"],
		"url-relative-weekdays":{"eergisteren":-2,"gisteren":-1,"vandaag":0,"morgen":1,"overmorgen":2},
		"autoclose-tags":["meta", "link", "img", "input"],
```
Here a variation on `"url-date-type":2`. Not weekday numbers but weekday names are used and to make it more complicated, for the days around today they use words like "today" or "tomorrow". These are defined in the `"url-relative-weekdays"` dict, with the value being the relative day to today. This dict is on calling integrated into the `"url-weekdays"` list.
* [[url-type|sourcefile#-url-type]] 13
```
	"base":{
		"url":["https://web-api-salt.horizon.tv/oesp/api/NL/nld/web/listings/"],
		"data-format":"application/json",
		"encoding":"utf-8",
		"accept-header":null,
		"url-type":13,
		"url-data":{
			"byStationId": ["channel"],
			"byStartTime": 14,
			"range":4,
			"sort": "startTime"},
		"url-date-type":1,
		"url-date-multiplier":1000,
		"default-item-count":100,
		...
		"data":{
			"total-item-count":[{"key":"totalResults", "default": 0}],
			"page-item-count":[{"key":"entryCount", "default": 0}],
```
As the last example a site using timestamps (`"url-date-type":1`) and returning a set number of records. A timestamp is the number of seconds since ...?, but here they use milliseconds. Hence the `"url-date-multiplier"` of 1000. The post-data here takes two [URL functions](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#available-url-functions) returning a range. Function 14 a date-range being the requested days and Function 4 a record-range. This page on returning holds two values, the total requested number of records and the number of returned records. The [value_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#value_def) `"total-item-count"` and `"page-item-count"` extract those. We will request the number of records given by `"default-item-count"` untill the number returned by `"total-item-count"` is reached. To that effect function 4 will return first `1-100`, then `101-200` etc.

Ones you have your URL definition in place you can test it and get a datatree to work with on developping the [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) with the two test scripts [[tv_grab_test_json.py source-example.com.json|debugging#testing-the-datafiles]] and  [[`tv_grab_test_source.py --grabber-name tv_grab_xx --test-modus base --source-id 1`|debugging#testing-the-sourcefiles-and-their-output]].

### The data_def
Most here works the same as with the channels [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def), but the data to extract is more complex. Especially the datetimes for the start and end-times of the programmes on HTML pages can be a challenge as often only times are provided with an implied date.

`<under construction>`

## Extras 

`<under construction>`

### Empty Channels

`<under construction>`

### The "**base-channels**" [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def)

`<under construction>`

### Detail pages

`<under construction>`

### Cattrans

`<under construction>`

### Rating

`<under construction>`

### Creating a virtual source
A virtual sourcefile is a simplified sourcefile that allows you to combine channel listings from two or more separate channels that share a common 'frequency' at separate times. If already a listing exists for that combination you do not need a virtual channel. You can simply combine extra listings into the existing one. Aside from this sourcefile the details about the combining are set in the [[graber datafile|creating_a_grabber_datafile]] through the [["combined_channels"|grabber_datafile#-combined_channels]], [["combined_channels-tz"|grabber_datafile#-combined_channels-tz]] and [["virtual-sub-channels"|grabber_datafile#-combined_channels-tz]] keywords.  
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
			"omroepbrabantsat": {"name": "Omroep Brabant (satelliet)", "group": 6, "icon": "omroep_brabant.png", "icongrp": 4},
			"veronicadxd": {"name": "Veronica / Disney XD (virtual)", "group": 1, "icon": "veronica_disney_xd2.png", "icongrp": 4},
			"zappbest": {"name": "NPO Zapp Xtra / Best (virtual)", "group": 1, "icon": "npo_zapp_xtra.png", "icongrp": 4}}}}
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
			"11-omroepbrabantsat": "omroepbrabantsat",
			"11-veronicadxd": "veronicadxd",
			"11-zappbest": "zappbest"},
    ...
	"combined-channels-tz":"Europe/Amsterdam",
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
		"11-veronicadxd": [
			{"chanid": "virtual-veronica", "start": "18:00", "end": "4:00"},
			{"chanid": "0-311", "start": "4:00", "end": "18:00"}],
		"11-zappbest": [
			{"chanid": "virtual-zappelin", "start": "4:00", "end": "20:00"},
			{"chanid": "virtual-best", "start": "20:00", "end": "4:00"}],
		"1-veronica": [
			{"chanid": "0-34", "start": "18:00", "end": "4:00"}, 
			{"chanid": "0-311", "start": "4:00", "end": "18:00", "slots": ["disney xd"]}],
		"1-ketnet-canvas-2": ["8-ketnet", "8-eenplus"],
		"1-nickelodeon": ["0-467"],
		"1-zappelin": [
			{"chanid": "4-288", "start": "4:00", "end": "20:00"},
			{"chanid": "4-283", "start": "20:00", "end": "4:00"}],
		"5-24443943080": ["0-301", "1-cbeebies"]},
	"virtual-sub-channels":{
		"virtual-veronica":{
			"start":"18:00",
			"end":"4:00",
			"3":"34",
			"1":"veronica",
			"5":"24443943190",
			"7":"veronica_jetix"},
		"virtual-zappelin":{
			"start":"4:00",
			"end":"20:00",
			"3":"64",
			"1":"zappelin",
			"4":"288",
			"5":"564193831242"},
		"virtual-best":{
			"start":"20:00",
			"end":"4:00",
			"3":"64",
			"1":"zappelin",
			"4":"283",
			"5":"564193831242"}},
```
Here you see two alternatives for combining "0-34" (Veronica) and  "0-311" (Disney XD). The first creates a "virtual-sub-channel" a virtual channel for Veronica and adds the Disney XD channel to it. The second one starts with an existing combined listing on source 1 and then merges the two separate listings into it. The disadvantage of the second one is that by default "1-veronica" is prime-source, so if the separate listings supply better data it might get overruled by the data from "1-veronica".  
Don't forget to add the sourceid to [["active_sources"|grabber_datafile#-active_sources]], [["prime_source_order"|grabber_datafile#-prime_source_order]] and [["sourceid_order"|grabber_datafile#-sourceid_order]].  
