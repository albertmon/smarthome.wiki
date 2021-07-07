# Introduction
I wanted to have a "Smart" Home, but it had to be _**my**_ smart home, without any service provider like Google, Apple or Amazon.
So the first and most important requirement was:  
**The system must be offline/stand-alone without any need for external services.**  
For home automation I chose Domoticz (Open Source, reliable community)  
For voice assistent I chose Rhasspy (Open Source, reliable community)  

# Rhasspy
The installation of Rhasspy is described [here](https://rhasspy.readthedocs.io/en/latest/)  
I will assume that Rhasspy is fully operational, Python3 and Git are installed.  
Execute the following steps (it is possible that copying/editing must be done using `sudo`):
1. Clone the smarthome repository in a directory of your choice, it will create a directory smarthome:  
  `git clone https://github.com/albertmon/smarthome.git`
2. Go to the rhasspy directory:  
  `cd smarthome/rhasspy`
3. Edit the file handler/intentconfig.py
* Check the urls for each subsystem (Rhasspy, Domo, Kodi, Smart citizen (SmartCity)) for the correct address and port
* Fixed strings are defined for speech that is returned by intents. Please add your language if it is not present. Just copy the `en` part, replace `en` by your language code (as used by rhasspy) and replace the english text with your translation.
4. Set a shell variable to point to the correct profile directory. Default on the pi is: /home/pi/.config/rhasspy/profiles/en for english, nl for dutch etc.:  
  `RHASSPY_PROFILE_DIR=/home/pi/.config/rhasspy/profiles/nl`
5. Copy the file sentences.ini to the profile directory:  
   `cp sentences.ini $RHASSPY_PROFILE_DIR`
6. Copy the handler directory to the profile directory:  
  `cp -r handler $RHASSPY_PROFILE_DIR`
7. In your browser goto the Rhassy settings page and configure the intenthandler to local command  
  Intent Handling: `Local Command`  
  Program: `/profiles/**en**/handler/intenthandler.py`  
  **Do not forget to change `en` with your language code!**
Now you can use the default sentences.ini. But it will probable not work. You have to change your device (names) and the idx's for domoticz!

# How to modify sentences.ini
First read carefully the part about [sentences.ini in the Rhasspy Manual](https://rhasspy.readthedocs.io/en/latest/training/#sentencesini)  
Look at the `sentences.ini` in the smarthome github ([look here](https://github.com/albertmon/smarthome/blob/main/rhasspy/sentences.ini)), edit and copy it to your Rhasspy profile dir.
### Passing parameters   
Much of the intent handling (as implemented) depends heavily on the tags mechanism. Tags are used to send parameters to the intent handler. In some contexts the term _slot_ is used for _tag_. (Technically: a _tag_ in sentences.ini is used to put a value in a _slot_ with the name of the tag)  
Essentially there are 2 ways to pass parameters:
1. By using the spoken value as in:  
  `[DomoSwitch]`  
  `put (on:On|off:Off){state} the (((library lamp):32)|(reading lamp):36){idx}`  
  In this example the spoken text `library lamp` is replaced by `32` and put in the parameter `idx` (slot with name idx)
2. As an extra parameter to the intenthander as in:  
  `[Dummy]`  
  `I love you (:){speech:I love you too}`  

For some intents there are required parameters (e.g. the index of a switch or scene in Domoticz)   
### Special Parameters  
A general optional parameter is `speech`. This enables you to let Rhasspy answer or acknowledge whatever you want.  
You can enhance the answer by adding parameters that will be replaced by the **original** tag value in the recognized speech. You can enclose the tagname by dots ('.'). This will be replaced by the original value of the tag, that is the value as recognized, not replaced by the string after an optional colon (':').  
  Example:  
  `[DomoSwitch]`  
  `put (on:On|off:Off){state} the (((library lamp):32)|(reading lamp):36){idx!int} (:){speech:I put  .state. the .idx.}`  
After switching On the reading lamp (36), Rhasspy will say: I put on the reading lamp. All parameters (state and idx) will be replaced by the original value, as Rhasspy heard it, so state will not be replaced by On, but by on (small difference) and idx not by 36 but by library lamp (big difference)

## Standard Intents
The intenthandler implements a small number of general purpose intents.  
### The intents are:  
1. Dummy: Do nothing  
  You can use this intent to let Rhasppy answer something, or ignore specific texts  
  Example:  
  `[Dummy]`  
  `what is your status (:){speech:all systems are operational within normal parameters}`  
2. Confirm: Used to give a positive answer to a question from Rhasspy  
  Example:  
  `[Confirm]`  
  `yes [i do]`  
3. Deny: Used to give a negative answer to a question from Rhasspy  
  Example:  
  `[Deny]`  
  `no [thanks]`  
4. GetTime: Return the current time in hours and minutes  
5. GetDate: Tell me what day it is today. Answer: today is monday september 9 2001  
  Example:   
  `[GetDate]`  
  `What day is today`  
6. Timer: Set a timer in minutes and seconds and sound an alarm when expired  
  Parameter: `seconds` Number of seconds before sounding the alarm  
  Parameter: `minutes` Number of minutes before sounding the alarm  
  Example:   
  `[Timer]`  
  `set a timer for (0..240){minutes} minutes and (0..59){seconds} seconds`  
  `set a timer for (0..240){minutes} minutes (0:){seconds}`  
  `set a timer for (0..240){seconds} seconds (0:){minutes}`  

7. DuckDuckGo: Send text to a search machine and speak the returned text. You can use your own slotnames. Just list the slotnames into `slots`.  
  Example:  
  `[DuckDuckGo]`  
  `what do you know about the album ($albums){album} [ from ($artists){artist}]  (:){slots:album artist}`  

Before you can use the next two intents you need to create a slots file `birthdays` with the correct structure. For every person the birthday must be given. You can use another name for the slots file. Take care to use the correct name in the intent!  
  Example:  
  jane:1-1-1980  
  (grandma smith):20-2-1940  
  (john cleese):27-10-1939  
  ...  
If the name contains spaces, use parentheses () around the name  
NOTE: Only two formats for dates are accepted: YYYY-MM-DD or DD-MM-YYYY. Only hyphens and digits are permitted, the year is always 4 digits, the month and day may be 1 or 2 digits long.  
NOTE: The slotname MUST be birthdays, otherwise the BirthDays intent will not work!  
The intents with birthdays are:  

7. GetAge: How many years old is someone.   
  Example:  
  `[GetAge]`  
  `how old is  ($birthdays){birthday}`  

9. BirthDays: Is it someones birthday or are there upcoming birthdays in the coming month?  
  Example:  
  `[BirthDays]`  
  `is it somebody s birthday`  
  `are there upcoming birthday s`  



## Domoticz
Class IntentDomo implements intents for Domoticz. Every intent accepts parameters.  
### The intents are:  
1. DomoScene: Set a Scene  
   Parameter: `idx` = scene id  
2. DomoDimmer: Set a dimmer to a certain level  
 Parameter: `idx` = switch id  
 Parameter: `level` = percentage of light required  
 Example:  
  `[DomoDimmer]`  
  `set the (bedroom lamp){idx:24} level on (0..100,5){level} [percent] (:){speech:i put .idx.  on .level. percent}  `
3. DomoSwitch Switch something on or off  
 Parameter: `idx` = switch id  
 Parameter: `state` = On or Off  
 Example:  
  `[DomoSwitch]`  
  `put (on:On|off:Off){state} the (((library lamp):32)|(reading lamp):36){idx} (:){speech:I put  .state. the .idx.}  `
4. DomoInfo: Get info from sensor in domoticz  
 Parameter: `idx` = sensor id  
 Parameter: `name` = name of data item in returned json. E.g. Temp or Data  
 Parameter (optional) `result` = String to replace with result (can only contain letters!)  
 To find the `idx` of an item you can go to Domoticz and edit the switch or scene or sensor and it will show you the idx.  
 To find the `name` of a data item you can call the api: `http://localhost:8080/json.htm?type=devices&rid=XXX`  
 If your Domoticz is not at localhost substitute localhost by the correct IP-address  
 Replace XXX by the correct idx and look for the name of the item you want to use in the result part of the json answer  
 Examples:  
 `[DomoInfo]`   
 `what is the temperature (:){idx:19} (:){name:Temp} (:){speech:the outside temperature is RESULT degrees celsius}`  
 `what is the electricity usage (:){idx:6} (:){name:Data} (:){result:MYRES} (:){speech:the electricity usage is MYRES}`  

5. DomoGetWind: Special case, Tells the wind velocity and direction  
  Parameter: `idx` = sensor id  
  Example:  
  `[DomoGetWind]`  
  `how strong is the wind?`  

5. DomoSun: Find values for dawn, sunrise, sunset and dusk and speak the result  
  Parameter: `speech` = text to speak with the times retrieved  
  The speech string can contain the keywords DAWN, SUNRISE, SUNSET and DUSK  
  These will be replaced by the value as received from Domoticz  
  Example:  
  `[DomoSun]`  
  `when does the sun set (:){speech:the sunset is at SUNSET it will be dark at DUSK}`  

## Kodi
To be done

## Smartcitizen
Class IntentSmartCity implements intents for Smart citizen  
Only one intent is implemented:  
1. SmartCityInfo - Retrieve information from a smart citizen sensor  
 Parameter: `kit` (required) - Kit number to retrieve from  
 Parameter: `idx` (required) - Device id from kit  
 Parameter: `speech` - text to speak with the result, see parameter result  
 Parameter: `result` (optional, default RESULT) - string to replace in speech with result  
 Parameter: `novalue` (optional, default "") - value to use when no result was received  
Example:  
`[SmartCityInfo]`  
`what is the air pressure [in amsterdam] (:){kit:12345} (:){idx:99} (:){speech:the air pressure is  RESULT kilo pascal}`  



