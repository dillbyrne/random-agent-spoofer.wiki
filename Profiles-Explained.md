A profile is a set of browser attributes and accept header values that RAS reads and applies to firefox in various ways (by modifying internal preferences, by injecting javascript and by modifying headers). These values are taken from real browsers and devices so they match with the real thing giving the expected result to sites. 

Many people mistake a profile with a simple user agent string, which as you can see below is not the case. 

An example profile is

```
"description":"Firefox 42.0 (Win 7 32)",
"useragent":"Mozilla/5.0 (Windows NT 6.1; rv:42.0) Gecko/20100101 Firefox/42.0",
"appname":"Netscape",
"appversion":"5.0 (Windows)",
"platform":"Win32",
"vendor":"",
"vendorsub":"",
"buildID":"",
"oscpu":"Windows NT 6.1; Win32",
"accept_encoding":"gzip, deflate",
"accept_default":"text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
"accept_lang":{
	"da-DK":"da,en-US;q=0.7,en;q=0.3",
	"de-DE":"de,en-US;q=0.7,en;q=0.3",
	"en-US":"en-US,en;q=0.5",
	"es-ES":"es-ES,es;q=0.8,en-US;q=0.5,en;q=0.3",
	"fr-FR":"fr,fr-FR;q=0.8,en-US;q=0.5,en;q=0.3",
	"it-IT":"it-IT,it;q=0.8,en-US;q=0.5,en;q=0.3",
	"ja":"ja,en-US;q=0.7,en;q=0.3",
	"ko-KR":"ko-KR,ko;q=0.8,en-US;q=0.5,en;q=0.3",
	"pt-PT":"pt-PT,pt;q=0.8,en;q=0.5,en-US;q=0.3",
	"ru-RU":"ru-RU,ru;q=0.8,en-US;q=0.5,en;q=0.3",
	"sv-SE":"sv-SE,sv;q=0.8,en-US;q=0.5,en;q=0.3",
	"sq-AL":"sq,sq-AL;q=0.8,en-us;q=0.5,en;q=0.3",
	"zh-CN":"zh-CN,zh;q=0.8,en-US;q=0.5,en;q=0.3"
},
"pixeldepth":"24",
"colordepth":"24",					"screens":"800x600,1024x600,1024x768,1152x864,1280x720,1280x768,1280x800,1280x960,1280x1024,1360x768,1366x768,1440x900,1400x1050,1600x900,1600x1200,1680x1050,1920x1080,1920x1200,2048x1152,2560x1440,2560x1600",
"profileID":"W36"
```

### Explanation of profile entries

* `Description` - A simple description of the profile. Usually consists of browser, version and Platform or OS version. This is also used in notifications and tooltips

* `useragent` - The useragent string for the profile
* `useragent` - The useragent string for the profile
* `useragent` - The useragent string for the profile

