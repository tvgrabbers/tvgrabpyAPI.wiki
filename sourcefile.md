##Creating a source file
Goto the [DataTreeGrab pages](https://github.com/tvgrabbers/DataTree/wiki)  
Goto the [DataTreeGrab data_def language page](https://github.com/tvgrabbers/DataTree/wiki/data_def_language)  
Goto  [the data_def language URL extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-url-extension)  
Goto the [DataTreeGrab Glossary](https://github.com/tvgrabbers/DataTree/wiki/Glossary)  
Goto the [DataTreeGrab Examples](https://github.com/tvgrabbers/DataTree/wiki/examples)  

The core of tv_grab_py_API is the [DataTreeGrab](https://github.com/tvgrabbers/DataTree/wiki) module. It manages all data retrieval, returning this data in a consistent way. A source file is a JSON dict consisting of several values used by tv_grab_py_API to identify and set-up the source and several [DataTreeGrab data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) defining how and what to fetch from that source. Tv_grab_py_API itself merges this data from the several source into one programme-listing and creates the xmltv outputfile. When creating a new **sourcefile** you should first add the needed [[root keywords|sourcefile#the-root-keywords]] continuing with first a "**channels**" data_def and next a "**base**" data_def. In this repository is a python script that can be used to test a sourcefile. It is still a bit crappy but we're working on a better alternative.  
These [DataTreeGrab data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) are:
 * "**channels**": containing a [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) defining how to collect a list of the channels supplied by this source. Alternative it can contain a dict listing the available channels. It must return at least a "channelid" and a "name" for every channel and optional a [[(channel) "group"|grabber_datafile#channel_groups]], an "icon" (as a 2 part tuple) and whether it is an "HD" channel. If the channels are grouped on several pages (url_type 3, 7, 11 and 14) it also must contain a "fetch_grp".
 * "**base-channels**": Like "channels", but it must contain a [data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) that is applicable to the base-pages. Normally it is only used when "channels" is absent, but if you have set the "write_info_files" debug option, in stead of fetching a separate page this data_def is used to check on line-up changes. 
 * "**base**": containing a [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) defining how to collect the base programme information. The allowed return keywords can be found in [[tv_grab_API.json|grabber_datafile#tv_grab_apijson]] under the "data_keys" keyword ordered by the expected data-type. Minimal a "start-time", a "stop-time", a "channelid" and a "name" must be returned.
 * "**detail**": containing a [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) defining how to collect a detail-page. To enable detail-page fetching this source must be present in [["detail_sources"|grabber_datafile#detail_sources]] and the [["detail_processor"|sourcefile#detail_processor]] keyword must be set True in this file.
 * "**detail2**": containing an alternative [data_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) defining how to collect a detail-page. At present not activated.

At least "**base**" and either "**channels**" or "**base-channels**" must be present.
See [[More about the data_defs|sourcefile#more-about-the-data_defs]] and [[keywords inside data_defs|sourcefile#keywords-inside-data_defs]] further down.

###The root keywords
Any keyword not set as mandatory can be ommited. The value given as default is then assumed.

####* file-name
* mandatory: **Yes**
* type: string  
* default: None  
* As of version: 1.0.0

The name of the sourcefile without the .json extension. It should consist of "source-" followed by the base url, e.g. "source-horizon.tv"

####* description
* mandatory: No  
* type: list of strings  
* default: None  
* As of version: 1.0.0

Just a text describing the file. It is not read.

####* name
* mandatory: **Yes**
* type: string  
* default: ""  
* As of version: 1.0.0

A string to identify the source in log messages. Should normally be the base url.

####* language
* mandatory: No  
* type: two char string  
* default: "en"  
* As of version: 1.0.0


####* is_virtual
* mandatory: No  
* type: boolean  
* default: False  
* As of version: 1.0.0

Marking this as the virtual source containing the virtual channels as set in [[combined_channels|grabber_datafile#combined_channels]]. There should only be one virtual source per grabber. It is a stripped source file in essence only containing a "channels" section defining the supplied chanids.

####* version
* mandatory: **Yes**
* type: integer  
* default: 0  
* As of version: 1.0.0

The same version number as in [[sources|grabber_datafile#sources]]

####* api-version
* mandatory: **Yes**
* type: list of integer  
* default: [1,0,0]  
* As of version: 1.0.0

The API version this source file is written for and expecting.

####* detail_processor
* mandatory: No  
* type: boolean  
* default: False  
* As of version: 1.0.0

Whether this source has detail-pages

####* site-timezone
* mandatory: No  
* type: string  
* default: "UTC"  
* As of version: 1.0.0

The timezone used by this site for its start and stop times.

####* without-full-timings
* mandatory: No  
* type: boolean  
* default: False  
* As of version: 1.0.0

HTML pages often only supply a start-time without a date. The date for the page is found at some central place. This means some extra checking is needed on passing the midnight hour raising the date by one day.

####* night_date_switch
* mandatory: No  
* type: integer  
* default: 0  
* As of version: 1.0.0

Some sites supply the data from the previous day till somewhere in the morning. Set this value to the hour the site generally starts supplying the data for the current day. Use the [[site-timezone|sourcefile#site-timezone]].

####* no_genric_matching
* mandatory: No  
* type: list of channelids  
* default: []  
* As of version: 1.0.0

In the old Dutch/Flemish grabber we also used a generic way on genre to catch some missed matches. This also gave a lot of false matches. This is a list of channelids to not apply generic matching on. As we have not implemented this generic matching mechanism in this API it is at present not used.

####* empty_channels
* mandatory: No  
* type: list of channelids  
* default: []  
* As of version: 1.0.0

Often a list of channels supplied by a site contains old IDs that do not contain any programme info or even raise an error. Those channelids can be added to this list.

####* alt-channels
* mandatory: No  
* type: dict  
* default: {}  
* As of version: 1.0.0

Sometimes a source uses two (or even more) channelids for one listing if that is shared by more broadcasters depending on which one is broadcasting. Add all secondary channelids as keyword with a two part list as value consisting of the main channelid and the main name. 

####* rating
* mandatory: No  
* type: dict  
* default: {}  
* As of version: 1.0.0

This is a dict to translate rating values found on this site to the ones defined in [[rating|grabber_datafile#rating]]. The keys are strings or chars found the values are the single char keys in [[rating|grabber_datafile#rating]].

####* cattrans
* mandatory: No  
* type: dict|dict of dicts  
* default: {}
* As of version: 1.0.0

Before the user enabled catrans function can be applied the genres as supplied by the several sources must be to some extend unified. Its format depends on the "cattrans type" set in [[sources|grabber_datafile#sources]]:
 * None: It is ignored
 * 1: It should be a dict of dicts. The keywords from every item are the genres that can be found on this source. The containing dict has at least the "default" keyword containing a two part list of a genre and subgenre to use. If the subgenre is an empty string the on the source found subgenre is substituted. Next to the default item other items can be supplied. If any of those keywords matches the subgenre found the containing two part list of a genre and subgenre is in stead of the default item used.
 * 2: It should be a dict, where the keywords are the subgenres found on the site and the values the genres that should get added.

####* cattrans_keywords
* mandatory: No  
* type: dict  
* default: {}  
* As of version: 1.0.0

Only applicable to "cattrans type" 2 sources. Whenever an unknown subgenre is encountered it is checked for keywords and when one is encountered the associated genre is added. The keys in this dict are those keywords where the values are the genres.

###Keywords inside data_defs
Inside the data_defs some keywords deviating from the [DataTreeGrab data_def language](https://github.com/tvgrabbers/DataTree/wiki/data_def_language) are recognized. **All [value_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#value_def) described below start their search at the [start_node](https://github.com/tvgrabbers/DataTree/wiki/Glossary#start_node) defined by the ["init-path"](https://github.com/tvgrabbers/DataTree/wiki/Glossary#init_def).**

####* url-type
* mandatory: **Yes**
* data_def keyword(s): "base", "base-channels", "channels", "detail", "detail2"  
* type: integer  
* default: 0  
* As of version: 1.0.0

url-type is an integer value, telling more about how the needed data should be retrieved. For all but the base-pages it should be set to `0`. It consists of two values that are logically added telling how days are retrieved and how channels are retrieved.  
For the channels
 * 1: Every channel has its own page
 * 2: All channels are together in one page. This can be either by default or by supplying a list of the wanted channels.
 * 3: The channels are grouped on two or more pages. In this case the **channels** [data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def) must return for every channel the group-page they are on through the "fetch_grp" keyword.  

And for the days:
 * 0: Every day has its own page
 * 4: All days can be fetched on one single page
 * 8: A set number of days is fetched, for instance a week from Monday till Sunday or starting today or 4 days starting today
 * 12: Every fetch returns a set number of records  
 
At present not all combinations are fully implemented or tested.   
Values of (1, 2, 3, 6, 9, 13) have been tested.   
A value of 5 should work.  
Values of (7, 10, 11, 14, 15) won't work jet.  
See [the data_def language URL extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-url-extension) for more about the other available keywords.

####* max days
* mandatory: No  
* data_def keyword(s): "base"  
* type: integer  
* default: 14  
* As of version: 1.0.0

The maximum number of days into the future that this source can supply. We never go further then 14 days as even when they do (like the rtl.nl site) it will not be reliable or complete. Also It can be that the source does not supply the same number of days for every channel. It is your choice on whether you set it to a value where every channel is covered or to the maximum value that it only covers for some channels.

####* today
* mandatory: No  
* data_def keyword(s): "base"  
* type: [value_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#value_def)  
* default: None  
* As of version: 1.0.0

Especially HTML sources often only give a start time for the programmes. They don't give a date or an end time. Also they do mostly not switch to the new day at midnight but somewhere later. Often there is a central place on the page with what the pages sees as the current date. This [value_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#value_def) should return this date value, so we can check if they have already made the day-switch.

####* date-check
* mandatory: No  
* data_def keyword(s): "base"  
* type: [value_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#value_def)  
* default: None  
* As of version: 1.0.0

Similar as the previous but it should give the date this page covers. We haven't jet implemented it. You should point to it from your programme definition, so you can there combine it with the start time. There are some techniques to detect past midnight start times we will explain later.

####* default-item-count
* mandatory: No  
* data_def keyword(s): "base"  
* type: integer  
* default: 0  
* As of version: 1.0.0

This is for sites returning a set number of records (see [[url-type|sourcefile#-url-type]]). It should hold this integer number.

####* total-item-count
* mandatory: No  
* data_def keyword(s): "base"/"data"  
* type: [value_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#value_def)  
* default: None  
* As of version: 1.0.0

This is for sites returning a set number of records (see [[url-type|sourcefile#-url-type]]). It should return from the page the total number of records your request count.

####* page-item-count
* mandatory: No  
* data_def keyword(s): "base"/"data"  
* type: [value_def](https://github.com/tvgrabbers/DataTree/wiki/Glossary#value_def)  
* default: None  
* As of version: 1.0.0

This is for sites returning a set number of records (see [[url-type|sourcefile#-url-type]]). It should return from the page the current number of records returned on your request. We can use it to compare with [[default-item-count|sourcefile#-default-item-count]]. If it is lower then we know we have reached the last page.

####* provides
* mandatory: No  
* data_def keyword(s): "detail", "detail2"  
* type: list of keywords  
* default: []  
* As of version: 1.0.0

This is for detail pages. It should hold a list of the keywords it can return, so we can check on whether it could potentially add for the current programme to the already known values. If not we won't fetch it.

###More about the data_defs
Primarily we point to the [DataTreeGrab data_def language page](https://github.com/tvgrabbers/DataTree/wiki/data_def_language) for the syntax in these [data_defs](https://github.com/tvgrabbers/DataTree/wiki/Glossary#data_def). Here we only focus on the extras. See also [[keywords inside data_defs|sourcefile#keywords-inside-data_defs]] for some add-ons. For the URLs we follow [the data_def language URL extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-url-extension) and only use the default functions. For the [the data_def language Link extension](https://github.com/tvgrabbers/DataTree/wiki/data_def_language#the-data_def-language-link-extension) we have defined some extra functions:
 * 101: This function is for the **"icon"** keyword in **"channels"** and **"base-channels"**.  
 It accepts one string value in data being a complete url to the icon. It compares the start of the url on whether it matches any of the values in [[logo_provider|grabber_datafile#-logo_provider]]. If a match is found it returns a two part tuple with first the second part of the URL and second the ID of the [[logo_provider|grabber_datafile#-logo_provider]]. If no match is found `('',-1)` is returned.
 * 102: Extract roles from a set of lists or named dicts  
 
 * 103: Extract roles from a string  
 
 * 104: Process a rating item  
 
 * 105: Check the text in data[1] for the presence of keywords to determine genre  
 
 * 106: split a genre code in a generic part of known length and a specific part  
 
 * 201: Originaly 107 which is also accepted, but by moving it to a 200 number it won't give a warning as it does not return a value. It returns unlisted values to infofiles in a fid 11 dict  
 
 * 202: Originaly 108 which is also accepted, but by moving it to a 200 number it won't give a warning as it does not return a value. It returns unlisted values to infofiles in a fid 10 list set  
 

