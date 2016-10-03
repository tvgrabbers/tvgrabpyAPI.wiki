#Creating the Grabber datafile
* [[The basics|creating_a_grabber_datafile#the-basics]]
  * [[Testing the Grabber datafile|creating_a_grabber_datafile#testing]]
  * [[roletrans|creating_a_grabber_datafile#roletrans]]
  * [[cattrans|creating_a_grabber_datafile#cattrans]]


##The basics
Before you go on to [[create a sourcefile|creating_a_sourcefile]] you need a basic grabber_datafile. Containing the keywords under [[Required|grabber_datafile#--required--]]. Part of them ([["sources"|grabber_datafile#-sources]], [["source_channels"|grabber_datafile#-source_channels]], [["active_sources"|grabber_datafile#-active_sources]]) you for now fill with an empty list or dict. They get filled after creating the first source. Some are simple, here you see them with the Dutch version:
```
	"data_version":0,
	"program_version":[1,0,0],
	"fetch-timezone":"Europe/Amsterdam",
	"language":"nl",
	"language_texts":{
		"and others":"e\\.a\\.",
		"and":"en",
		"gap text":"Programmainfo en Reclame"},
	"channel_groups":{
		"0":"Active Channels",
		"99":"Other"},
	"cattrans_unknown":"Overige",
	"unknown_program_title":"Geen Programmagegevens Beschikbaar",
    "sources":{},
    "source_channels":{},
    "active_sources":[],
```
You set a timezone and language or leave them to the defaults: "UTC" and "en" and you give your language version for the others. This leaves two others: [["roletrans"|grabber_datafile#-roletrans]] and [["cattrans"|grabber_datafile#-cattrans]]. These are default translation tables the user can adapt in tv_grab_xx_py.set.   
You save the file as `tv_grab_xx.json`, where `xx` should be replaced by your country code like: `nl`, `gb`, `de`.

### Testing
You can use `./tv_grab_test_json.py tv_grab_xx.json` to test the syntax. It first will test for json errors like a missing comma or so. Next it will try to recognize all the keywords and check on values and keywords being of the right type. It also will check for instance if a used sourceid is defined under the `sources`keyword. Keywords are seperated in required, sugested and optional and on whether they have a default value. By default any optional keys not present are not listed in the report. In many situations several syntaxes are possible, if a valid syntax is found, this also by default is not listed. If you want to get a full report, add after the filename a second option `-1` and, as this full report can be quite long, pipe it to a file like: `./tv_grab_test_json.py tv_grab_xx.com.json -1 > testreport.txt`.

###roletrans
[["roletrans"|grabber_datafile#-roletrans]] you can leave basic to start with, adding values when you encounter them or you can already add some common translations in your language to the lists:
```
	"roletrans":{
		"director": ["director"],
		"actor": ["actor"],
		"guest": ["guest"],
		"writer": ["writer"],
		"composer": ["composer"],
		"presenter": ["presenter"],
		"reporter": ["reporter"],
		"commentator": ["commentator"],
		"adapter":[ "adapter"],
		"producer": ["producer"],
		"editor": ["editor"]},
```
###cattrans
For [["cattrans"|grabber_datafile#-cattrans]] you have to do some thinking. The process uses a two step translation with the second step being optional to the user. Both this table for the second step and the per source table in every [[sourcefile|sourcefile#-cattrans]] for the first step deliver defaults for setting up the user editable tables in tv_grab_xx_py.set. So they do not need to be complete. The tables in tv_grab_xx_py.set get updated on encountering new genre/subgenre sets, using [["cattrans_unknown"|grabber_datafile#-cattrans_unknown]] for new, unknown genres found in the first step.  
In general the cattrans tables in the source should translate source specific genre/subgenre sets to a common set of genres with either taking the subgenre from the source or also translating to common subgenres. The second step is next meant to translate to single genres that will be understood by the program used by the user. My set translates to English genres understood by MythTV. The lists contain sets of genre/subgenre or single genres to translate to the keywords. An empty subgenre means any subgenre will do. The last list `["", ""]`under "Unknown" ensures that any undefined value gets translated to "Unknown".
```
	"cattrans": {
		"News":[
			["nieuws/actualiteiten", ""],
			["news", ""],
			["info", ""]],
		"Sports":[
			["sport", ""]],
		"Documentary":[
			["documentaire", ""],
			["info", "documentary"],
			["informatief", "documentaire"]],
		"Art/Music":[
			["muziek", ""],
			["magazine", "muziek"],
			["amusement", "muziekshow"],
			["amusement", "muziekprogramma"],
			["amusement", "dansprogramma"],
			["amusement", "variete"]],
		"Arts/Culture":[
			["amusement", "cabaret"],
			["amusement", "sketches"],
			["amusement", "stand-up comedy"],
			["amusement", "stand-up comedy, sketches"],
			["informatief, kunst en cultuur", ""],
			["kunst/cultuur", ""],
			["kunst en cultuur", ""]],
		"Talk":[
			["amusement", ""],
			["informatief, amusement", ""],
			["informatief", "praatprogramma"],
			["magazine", ""],
			["talks", ""],
			["talkshow", ""]],
		"Game":[
			["amusement", "quiz"],
			["amusement", "spelshow"]],
		"Children":[
			["jeugd", ""],
			["informatief", "jeugdprogramma"],
			["serie/soap", "jeugdserie"],
			["serie/soap", "animatieserie"],
			["serie/soap", "tekenfilmserie"]],
		"Educational":[
			["educatief", ""],
			["informatief", ""]],
		"Home/How-to":[
			["amusement", "klusprogramma"],
			["amusement", "hobbyprogramma"],
			["amusement", "lifestyleprogramma"],
			["amusement", "modeprogramma"]],
		"Cooking":[
			["magazine", "culinair"],
			["amusement", "kookprogramma"],
			["informatief, amusement", "kookprogramma"]],
		"Health":[
			["magazine", "medisch"],
			["informatief", "gezondheid"],
			["informatief", "fitnessprogramma"],
			["informatief", "gymnastiekprogramma"],
			["informatief", "medisch programma"],
			["informatief", "medisch praatprogramma"]],
		"Science/Nature":[
			["wetenschap", ""],
			["natuur", ""],
			["magazine", "natuur"],
			["magazine", "weten"],
			["info", "science"],
			["informatief, wetenschap", ""],
			["informatief", "wetenschappelijk programma"],
			["informatief", "techniek"]],
		"Bus./financial":[
			["magazine", "zaken"],
			["info", "business"]],
		"Religion":[
			["religieus", ""]],
		"Adult":[
			["amusement", "erotisch programma"]],
		"Film":[
			["film", ""],
			["korte film", ""]],
		"Reality":[
			["amusement", "realityserie"],
			["informatief", "docusoap"],
			["informatief", "realityprogramma"],
			["informatief", "realityserie"]],
		"Drama":[
			["serie/soap", ""],
			["serie/soap", "dramaserie"]],
		"Soap":[
			["serie/soap", "soap"]],
		"Comedy":[
			["amusement", "komedie"],
			["serie/soap", "comedyserie"],
			["serie/soap", "komedieserie"]],
		"Crime/Mystery":[
			["serie/soap", "detectiveserie"],
			["serie/soap", "misdaadserie"]],
		"Sci-fi/Fantasy":[
			["serie/soap", "sciencefictionserie"],
			["serie/soap", "fantasyserie"]],
		"Action":[
			["serie/soap", "actieserie"]],
		"Unknown":[
			["overige", ""],
			["", ""]]},
```
With the basic settings in place you can continue with creating your first [[sourcefile|creating_a_sourcefile]].
