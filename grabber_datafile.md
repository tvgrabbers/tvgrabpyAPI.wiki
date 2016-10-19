#Grabber datafile Syntax

This is a JSON data-file that together with [tv_grab_API.json](https://github.com/tvgrabbers/sourcematching/blob/master/tv_grab_API.json) is retrieved from internet on every run (except when run with `--use-only-cache` or `-u`, when the local file is used) and that contains all the frontend specific data. If you name your frontend `tv_grab_xx.py`, you name this file `tv_grab_xx.json`. You can also use the dutch/flemish file [tv_grab_nl.json](https://github.com/tvgrabbers/sourcematching/blob/master/tv_grab_nl.json) as reference. If a satisfactory default is given, you can leave out the keyword. The following keywords are recognized:

####--Required--  
#####* active_sources
* type: list of integer  
* default: []  
* As of version: 1.0.0  

A list of the source ids as defined in the [[sources|grabber_datafile#sources]] dict. If you need to (temporarily) disable a source, remove it from this list. Any source id not present both here and in [[sources|grabber_datafile#sources]] is removed. It basically has the same effect as a user using the `disable-source` option, but then globally. The order of the sources is also the order in which they are merged. So name the most stable sources first!

#####* cattrans
* type: dict  
* default: {}  
* As of version: 1.0.0  

This is the start value for the corresponding user editable list in "tv_grab_xx.set". It's a dict with the (english) genre name as key and a list of genre/subgenre two part list-items to translate into it. The [[catrans|sourcefile#cattrans]] translation tables in the several source files should try to translate to these sets.

#####* cattrans_unknown
* type: string  
* default: ""  
* As of version: 1.0.0  

The genre text to use if there is no known genre.

#####* channel_groups
* type: dict  
* default: {}  
* As of version: 1.0.0  

These are the channel groups use to group the channels in the configuration. It consists of pairs of stringed integer IDs and descriptive names. You can either use values on the source to assign a group to a channel or you can use the [[channel_grouping|grabber_datafile#channel_grouping]] dict to assign a group.  
There are two default groups, that you here can give a name in your language:
 * 0: Active Channels: If the user turns on the `group_active_channels` options all active channels are on running `--configure` placed here (while retaining their original groupID)
 * 99: Other: Any channel not assigned a group is placed here

#####* data_version
* type: integer  
* default: 0  
* As of version: 1.0.0  

The version number of this file. See [[warning_message|grabber_datafile#warning_message]] about its use.

#####* language_texts
* type: dict  
* default: None  
* As of version: 1.0.0  

This are some translations to the local language. At present we only use it on splitting lists of actors and others. We have to exclude this last text "and others" and we have to replace a possible "and" in place of the last comma. At need new items will be added.

#####* program_version
* type: string  
* default: "1.0.0"  
* As of version: 1.0.0  

The version of the latest stable frontend. Normally this would be 1.0.0 but for the Dutch/Flemish frontend it is 3.0.0 as the API comes from the stand-alone version 2.2.*.  
It is compared to the version of the running frontend and when higher the below [[version_message|grabber_datafile#version_message]] is printed in the log.

#####* roletrans
* type: dict of lists  
* default: None  
* As of version: 1.0.0  

When processing a credits list we must be able to determine what they do. This dict contains a list of aliases to any of: ["director", "actor", "guest", "writer", "composer", "presenter", "reporter", "commentator", "adapter", "producer", "editor"] with these as the key value. This is the starting value of the corresponding user editable list in "tv_grab_xx.set"

#####* source_channels
* type: dict of dicts  
* default: {}  
* As of version: 1.0.0  

This is a dict with for every source (with the source id as stringed integer key) a dict of chanid/local channelid pairs. This is where you link the channels from the separate sources together and is used by `--configure`. Any local channelid not present in these dicts gets a default chanid of `<sourceid>-<channelid>`. These chanids are also the xmltvIDs unless the user has set an xmltv_alias in his configuration. Also if the user has set the compat option it is appended with the [[compat_text|grabber_datafile#compat_text]] value. This to follow the xmltv recommendations.

#####* sources
* type: dict of dicts  
* default: None  
* As of version: 1.0.0  

This is the list of sources with some basic information. The keyword for every source is a unique stringed integer used in the rest of this file and in the program to identify this source. It must be higher the `0`. `0` and negative numbers are reserved for internal use like theTVDB, which has ID `-1`. You can define the following values:
 * "json file": the name of the source-file without the `.json` extension
 * "json_url": an optional different url from where to get the file. Defaults to [[source-url|grabber_datafile#source-url]]
 * "version": the integer version of the source-file as present on the url location. After downloading the file is locally stored as `<json file>.<version>.json`. It is only downloaded if not found locally. So on important updates to the source-file you increase the version number here and in the sourcefile.
 * "cattrans type": this can be 1, 2 or null meaning:
  * null: the source contains no genre information (default)
  * 1: the source contains genre values and possibly subgenres, that are through the [[cattrans table|sourcefile#cattrans]] in the source file translated to standard grabber genre/subgenre sets
  * 2: the source only contains a value usable as subgenre, that is through the [[cattrans table|sourcefile#cattrans]] in the source file and some generic matching combined with a standard grabber genre
 * "cattransid": a unique integer id used for updating and reading the translation tables in tv_grab_xx.set. Only needed when the previous value is set to 1 or 2.

#####* unknown_program_title
* type: string  
* default: ""  
* As of version: 1.0.0  

If for whatever reason no programme title was found, this text is supplied as title and the programme is marked as a gap to be filled in by other sources. It should say something like "No programme details available" or "No transmission"

####--Sugested--  
#####* channel_grouping
* type: dict of lists  
* default: {}  
* As of version: 1.0.0  

This is a dict with all the [[channel_groupIDs|grabber_datafile#channel_groups]] as stringed integer keys and a list of chanids appointed to that group as values

#####* fetch-timezone
* type: string  
* default: "UTC"  
* As of version: 1.0.0  

This is the timezone for where your grabber is meant to be used. Next to this timezone, every source file has a timezone defined for all the datetimes grabbed from that source, there is a user changeable [[output_tz|frontend]] defaulted in your frontend and a [[combined-channels-tz|grabber_datafile#-combined-channels-tz]]. All timezones default to UTC, which is also used for all internal datetime calculations.

#####* groupslot_names
* type: list of strings  
* default: []  
* As of version: 1.0.0  

For several reasons sources do not provide detailed information on specific time-slots. This can for example be because a different channel fills in that slot or they do not have the information (jet) and they use names like: "night-programmes", "kids-season", "no info available" or the name of that other channel. All those names can be added to this list and any subsequent source with more info may replace that slot with details.

#####* logo_names
* type: dict of lists  
* default: {}  
* As of version: 1.0.0  

Every item in this dict consists of an chanid as keyword containing a two part list. The first being a stringed integer [[logo_providerID|grabber_datafile#logo_provider]] and the second the name of the logo as should be appended to the base-url. If you leave out an extension ".png" is added.

#####* movie_genres
* type: list of strings  
* default: []  
* As of version: 1.0.0  

A list of genres that should be recognized as a movie.

#####* prime_source_order
* type: list of integer  
* default: []  
* As of version: 1.0.0  

The `prime_source` for a channel is the source delivering the timings and the title of the programmes. If no prime_source is set for a channel, the first source in this list available for that channel is used as `prime_source`. So order your sources in this list with the most dependable first. The rest of the sources are ordered according to the [[active_sources|grabber_datafile#active_sources]] list.

#####* prime_source_groups
* type: dict  
* default: {}  
* As of version: 1.0.0  

Here you can set a default `prime_source` per [[channel_group|grabber_datafile#channel_groups]]. The keyword is the stringed channel_group and the value the source-id to be used as default `prime_source`.

#####* prime_source
* type: dict  
* default: {}  
* As of version: 1.0.0  

The same as `prime_source_groups` but now on individual chanids.

#####* rating
* type: dict  
* default: None  
* As of version: 1.0.0  

There are numerous rating system, excluding here the star-rating that is handled independently. In the Netherlands we have "kijkwijzer" meaning "viewpointer" or "viewwiser". It stipulates a minimal age and the presence of violence, sex etc. Here you can define it. The dict has three prime keywords:
 * "name": The name of the system that will be added as name to the xmltv rating tag.
 * "unique_codes": a dict of mutual exclusive items. For instance age limits
 * "addon_codes": a dict of further descriptive items

Every rating item is a dict with a one digit code as key and containing the following keywords:
 * "code": A short one word text like "12+" or "sex"
 * "text": A longer one line descriptive text
 * "icon": An url to an icon depicting it.

depending on the user setting of ratingstyle a rating is processed in four different ways:
 * "long": For every item a tag is added with the "text" and the "icon"
 * "short": For every item a tag is added with the code and the icon
 * "single": The code for the single "unique_code" and the single digit keywords for the "addon_codes" are concatenated into a single string, which is added as a single tag. This is especially for MythTV as it only reads one rating item with a maximum string-length of about 12 charcters.
 * "none": It is ignored.

#####* series_genres
* type: list of strings  
* default: []  
* As of version: 1.0.0  

A list of genres that should be recognized as a series.

#####* sourceid_order
* type: list of integer  
* default: []  
* As of version: 1.0.0  

This is a less important list. It determines which source delivers the main ID to identify a programme. Always place the [[detail_sources|grabber_datafile#detail_sources]] at the start.

#####* sports_genres
* type: list of strings  
* default: []  
* As of version: 1.0.0  

A list of genres that should be recognized as a sports event.

#####* version_message
* type: list of strings  
* default: None  
* As of version: 1.0.0  

The above message text where every string in the list is a separate line.

#####* warning_message
* type: dict of lists of strings  
* default: None  
* As of version: 1.0.0  

This is similar to [[version_message|grabber_datafile#version_message]], but triggered by increasing the [[data_version|grabber_datafile#data_version]]. Every time you raise the [[data_version|grabber_datafile#data_version]] you add a message with the new [[data_version|grabber_datafile#data_version]] as keyword. In JSON a dict can only have string keywords, so enclose the number in double quotes! (a stringed integer) You increase the [[data_version|grabber_datafile#data_version]] whenever you change anything to this file or one of the [[sourcefiles|sourcefile]] that requires the user to run with `--configure` to implement it. Every string in the list is a separate line.

####--Optional--  
#####* channel_rename
* type: dict  
* default: {}  
* As of version: 1.0.0  

By default a channel is named by the name retrieved from the first source. This is a dict of chanid/channel name pairs to overrule this naming.

#####* channelprogram_rename
* type: dict of dicts  
* default: {}  
* As of version: 1.0.0  

Channels often have their own propriety name for programmes like news-shows. Some sources use these propriety names other use simply "news". This can make matching among the sources difficult. This keyword contains a dict with the chanids as keyword containing a dict of general name/propriety name pairs. Any programme on that channel with one of the general names gets renamed to the propriety name. See also [[titlerename|grabber_datafile#titlerename]]

#####* combined_channels
* type: dict of lists  
* default: {}  
* As of version: 1.0.0  

You can combine multiple channel-listings. Either by adding a channel to an existing listing or by combining them in a virtual channel. In the later case you have to create a virtual source.
Every item in this dict has an existing chanid or a virtual chanid as key and it contains a list of channels to combine into it. Every channel can be as simple as a chanid or can be a dict with more information on how to combine. It can have the following keywords:
 * "chanid": The chanid to combine
 * "start": The time this channel starts transmitting using 24 hour system and the above [[timezone|grabber_datafile#combined_channels-tz]]
 * "end": The time this channel stops transmitting using 24 hour system and the above [[timezone|grabber_datafile#combined_channels-tz]]
 * "slots": A list of [[group_slots|grabber_datafile#groupslot_names] in the parent channel that should be filled with the programmes from this channel.

It is further handled according to the following rules:
 * If start or end time is invalid, it is removed.
 * Next missing start/end times will get replaced by 0:00/24:00
 * If the children do overlap, end times will get truncated! So if they align you can leave out end times, but partially leaving out start times will probably result in a cuckoo pushing the other(s) out!
 * If you want a child to fill-up certain slots, you can add a slots keyword followed by a list of names. If you also have provided times, this will only happen in that time span.

#####* combined-channels-tz
* type: string  
* default: "UTC"  
* As of version: 1.0.0  

The timezone used for the timings in the below [[combined_channels|grabber_datafile#combined_channels]] dict.

#####* compat_text
* type: string  
* default: self.compat_text as set in the [[frontend|frontend]]  
* As of version: 1.0.0  

The xmltv standard suggests using xmltvIDs ending with a domain name. A user can choose to do this by setting the compat option. Then this text is added to the chanids to create the xmltvID. You can also set it in your [[frontend|frontend]].

#####* description
* type: list of strings  
* default: None  
* As of version: 1.0.0  

Just a text describing the file. It is not read.

#####* detail_sources
* type: list of integer  
* default: []  
* As of version: 1.0.0  

These are the sources that next to their base-pages also have detail-pages per programme. Order them in order of preference. Only one detail page per programme is fetched on any single run.

#####* detailed_genres
* type: list of strings  
* default: []  
* As of version: 1.0.0  

This is the start value for the corresponding user editable list in "tv_grab_xx.set". It is a list of genres to include in detail-page lookups. Next to existing genres also "none" and "all" are recognized for prgrammes woithout genre and to include all programmes.

#####* episode exclude genres
* type: list of strings  
* default: []  
* As of version: 1.0.0  

This is a list of genres to not add season/episode numbers. If these are present MythTV will ignore genre and mark them as a series. So this should contain your values for Sport and Movie genres.

#####* generic_channel_genres
* type: dict of lists  
* default: None  
* As of version: 1.0.0  

You can for a channel set a default genre. This is only applied if no other genre was delivered by any of the sources. It applies especially to radio stations, sports channels, movie channels, news channels and kids channels.  
It consists of a set of genres as keys containing a list of chanids.

#####* group language
* type: dict  
* default: {}  
* As of version: 1.0.0  

This is a set of stringed integer groupIDs and two letter languages IDs. They are mainly used on determining which language to use on finding a match on theTVDB.com.

#####* group_order
* type: list of integer  
* default: []  
* As of version: 1.0.0  

The order in which to write the [[channel_groups|grabber_datafile#channel_groups]] to the configuration file. Group `0` should be first and `99` last.

#####* groupnameremove
* type: list of strings  
* default: []  
* As of version: 1.0.0  

This is the start value for the corresponding user editable list in "tv_grab_xx.set". It contains a list of generic prefixes to titles to subtract.

#####* language
* type: string  
* default: "en"  
* As of version: 1.0.0  

This is the expected language from your sources and used to indicate language in the xmltv output file and the default language used for theTVDB.com.

#####* logo_provider
* type: dict  
* default: {}  
* As of version: 1.0.0  

In [tv_grab_API.json](https://github.com/tvgrabbers/sourcematching/blob/master/tv_grab_API.json) this dict is also present. It is a set of stringed integer IDs and base-urls. You can use the urls in [tv_grab_API.json](https://github.com/tvgrabbers/sourcematching/blob/master/tv_grab_API.json) or here add your own with IDs of 101 and higher.

#####* logo_source_preference
* type: list  
* default: "logo_source_preference" as set in [tv_grab_API.json](https://github.com/tvgrabbers/sourcematching/blob/master/tv_grab_API.json) with missing "logo_providers" added on start-up in ascending order.  
* As of version: 1.0.0  

If you set it, keep value 99 as the first. This is a user setable logo and should always have highest preverence.

#####* merge_into
* type: dict  
* default: {}  
* As of version: 1.0.0  

It can happen that you add a chanid to another one. This would mean that for users the chanid and thus the xmltvID could change. Through this dict you can make this more painless to the user by providing him/her if possible with an xmltv_alias. In any case where either of the two chanids is found active a message is printed to the log, telling the user what is done and if needed an xmltv_alias is set. If both were found active only a message is printed.  
This dict contains a dict with the remaining chanid as key. The value is a dict containing four keys with information about the chanid to be canceled:
 * "chanid": The chanid to be permanently merged into the previous chanid
 * "sources": A dict with a set of sourceid/local channelid pairs from this chanid that is merged into it (The integer sourceids should be stringed!)
 * "date": For your own benefit, so you know when (maybe three month later) to make it permanent.
 * "message": A list of strings containing a short message describing why to the user, that together with a system message describing the specific actions is written to the log. Every string in the list is a separate line.

#####* source-url
* type: string  
* default: self.source_url as defined in your frontend  
* As of version: 1.0.0  

This is the location on internet where your source-files are stored. You can also define one on a per source basis.

#####* titlerename
* type: dict  
* default: {}  
* As of version: 1.0.0  

This is like [[channelprogram_rename|grabber_datafile#channelprogram_rename]], but is not channel specific and is the start value for the corresponding user editable list in "tv_grab_xx.set". Sometimes sources use different names for the same series, like "NCIS" and "navy NCIS". This dict is a set of key value pairs, where programmes with the key value as title should be renamed to the containing value.

#####* ttvdb disable groups
* type: list of integer  
* default: []  
* As of version: 1.0.0  

These are [[channel_groups|grabber_datafile#channel_groups]] to exclude from theTVDB lookup. Any radio channel and probably regional channels should be excluded.

#####* ttvdb langs
* type: list of string  
* default: ["en"]  
* As of version: 1.0.0  

The default languages to include in theTVDB requests. The language set for the [[channel_group|grabber_datafile#channel_groups]] the channel is part of is included.

