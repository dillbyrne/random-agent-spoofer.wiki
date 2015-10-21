This section is currently being rewritten for the upcoming release of version 0.9.5.4

## Installation

To install the addon please see the [installation instructions](https://github.com/dillbyrne/random-agent-spoofer/wiki/Installation-instructions). 


## What is a profile ?

A profile is a set of browser attributes and accept header values that RAS reads and applies to firefox in various ways (by modifying internal preferences,by injecting javascript and by modifying headers). These values are taken from real browsers so they match the real thing. Many people mistake a profile with a simple user agent string, which as you can see below is not the case. 

An example profile is

```
"description":"Chrome 36.0.1985.67 (Win 7 32)",
"useragent":"Mozilla/5.0 (Windows NT 6.1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/36.0.1985.67 Safari/537.36",
"appname":"Netscape",
"appversion":"5.0 (Windows NT 6.1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/36.0.1985.67 Safari/537.36",
"platform":"Win32",
"vendor":"Google Inc.",
"vendorsub":"",
"buildID":"",
"oscpu":"",
"accept_encoding":"gzip,deflate,sdch",
"accept_default":"text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8",
"accept_lang":"en-US,en;q=0.8",
"pixeldepth":"24",
"colordepth":"24",
"screens":"800x600,1024x600,1024x768,1152x864,1280x720,1280x768,1280x800,1280x960,1280x1024,1360x768,1366x768,1440x900,1400x1050,1600x900,1600x1200,1680x1050,1920x1080,1920x1200,2048x1152,2560x1440,2560x1600",
"profileID":"W1"
```


## Tabs

There are 5 tabs in the RAS Panel 



* `Profile Tab` - See [Profile Tab Usage](https://github.com/dillbyrne/random-agent-spoofer/wiki/Profile-Tab-Usage)

* `Headers Tab` - See [Headers Tab Usage](https://github.com/dillbyrne/random-agent-spoofer/wiki/Headers-Tab-Usage)

* `Options Tab` - See [Options Tab Usage](https://github.com/dillbyrne/random-agent-spoofer/wiki/Options-Tab-Usage)




* `Whitelist Tab` - This section allows specifying a whitelist profile and sites for which it is applied.

![Whitelist Tab](https://cloud.githubusercontent.com/assets/2903711/10640904/d5cf3544-780e-11e5-9495-fdfc25489a39.png)

* `About Tab` - This section specifies useful links such as how to report a problem and a link to this user manual

![About Tab](https://cloud.githubusercontent.com/assets/2903711/10640906/d5cfea3e-780e-11e5-8e16-4adf3ba8898a.png)


## Profile Tab 
 
TODO

## Headers Tab




## Whitelist Tab

For whitelist usage please see the [Whitelist usage](https://github.com/dillbyrne/random-agent-spoofer/wiki/Whitelist-Tab-Usage)

## About Tab

This tab lists the contributors and licence information in addition to the following links

* Source code - Links to the github repository
* Report problems - Links to the bug reporting guide
* Wiki - Links to the wiki hosted on github
* User manual - links to this guide
* Suggest improvements - Links to the github issue tracker



## Context Menu Options

![RAS Context Menu](https://addons.cdn.mozilla.net/user-media/previews/full/166/166848.png?modified=1445265457)

![RAS Temporary Email Option](https://addons.cdn.mozilla.net/user-media/previews/full/166/166850.png?modified=1445265457)
