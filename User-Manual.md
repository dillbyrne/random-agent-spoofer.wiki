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

* `Profile Tab` - This allows setting the current browser profile and toggling the addon state

![Profile Tab](https://cloud.githubusercontent.com/assets/2903711/10640902/d5a5de06-780e-11e5-94c1-b29724acd132.png)

* `Headers Tab` - This allows setting of spoofing header options

![Headers Tab](https://cloud.githubusercontent.com/assets/2903711/10640903/d5cc492e-780e-11e5-8d08-4bdf33d849a3.png)

* `Options Tab` - This allows setting of extra privacy options such as canvas blocking, screen spoofing, etc

![Options Tab](https://cloud.githubusercontent.com/assets/2903711/10640905/d5cf917e-780e-11e5-8ffa-403766eaa3d9.png)

* `Whitelist Tab` - This allows specifying a whitelist profile and sites for which it is applied.

![Whitelist Tab](https://cloud.githubusercontent.com/assets/2903711/10640904/d5cf3544-780e-11e5-9495-fdfc25489a39.png)

* `About Tab` - This specifies useful links such as how to report a problem and a link to this user manual

![About Tab](https://cloud.githubusercontent.com/assets/2903711/10640906/d5cfea3e-780e-11e5-8e16-4adf3ba8898a.png)


## Profile Tab 
 
TODO

## Headers Tab

* `Disable Authorization header` - Prevents the authorization header from being sent by the browser. Many browsers allow web sites to send hidden authentication data to third party sites. Example: <link rel="stylesheet" type="text/css" href="http://Session:638431048@example.com/auth.css.php">

    This may either happen directly on the current page or in an iframe, and does NOT need JavaScript. If additionally iFrames and JavaScript are used, even the currently loaded page may get your ID. This data is deleted when the browser is closed, but, except for this, has the same effect as third party cookies.

* `Send Spoofed If-None-Match headers` - As ETags are cached by the browser, and returned with subsequent requests for the same resource, a tracking server can simply repeat any ETag received from the browser to ensure an assigned ETag persists indefinitely. To combat this we send a random alphanumerical string that never matches the resource and the browser is forced to redownload the item. I plan to improve on this so we eventually send nothing . You can test it at http://lucb1e.com/rp/cookielesscookies/ 

* `Send Spoofed X-Forwarded-For header` - This is optional and sends a spoofed but valid random IP address or a user specified one. The X-Forwarded-For (XFF) HTTP header field is a de facto standard for identifying the originating IP address of a client connecting to a web server through an HTTP proxy or load balancer . for more information see https://en.wikipedia.org/wiki/X-Forwarded-For 

    **Note: this will not hide your IP but it can make it look like you used a proxy**

    * `Random` - A random IP address will be chosen.

    * `Custom` - A custom IP address can be specified. It is validated in real time. A green border means the IP is valid and a red border means the IP is invalid. In the case of an invalid IP. The last known valid IP will be used.

* `Send Spoofed Via headers` - This is optional and sends a spoofed but valid random IP address or a user specified one. The via header is similar to the `X-Forwarded-For` header. It will make it look like the request was routed through a gateway. 

    The Via general-header must be used by gateways and proxies to indicate the intermediate protocols and recipients. For example, a request message could be sent from an HTTP/1.0 user agent to an internal proxy code-named "fred", which uses HTTP/1.1 to forward the request to a public proxy at nowhere.com, which completes the request by forwarding it to the origin server at www.ics.uci.edu. The request received by www.ics.uci.edu would then have the following `Via` header field: 

    `Via: 1.0 fred, 1.1 nowhere.com (Apache/1.1)`

    **Note: this will not hide your IP but it can make it look like you used a gateway or proxy**

    * `Random` - A random IP address will be chosen.

    * `Custom` - A custom IP address can be specified. It is validated in real time. A green border means the IP is valid and a red border means the IP is invalid. In the case of an invalid IP. The last known valid IP will be used.

* `Referer header` - This allows sending or blocking of the `Referer` header. The `Referer` request-header field allows the client to specify the address (URI) of the resource from which the URL has been requested.

    * `None` - Do not send the referer header at all
    * `Default` - Use the default referer settings

* `DNT header` - This allows sending or blocking of the Do Not Track header. https://en.wikipedia.org/wiki/Do_Not_Track

    * `None` - Do not send the DNT header at all
    * `Enabled` - Adds a header (DNT: 1), indicating that the user does not want to be tracked. The browser user has no control over whether the request is honoured by the site or not.

### Accept Headers

The accept headers are enabled by default. This means that each of the headers will be used when a profile is selected. The header values are defined in the profile and match that profile. 

**Note: It is highly recommended to leave these enabled so the headers sent by your browser match the rest of the profile. If you disable these you will stand out if using a non firefox profile as the headers will not match**

* `Spoof Accepted Documents` - Uses the `Accept` header defined in the current profile
* `Spoof Accepted Encodings` - Uses the `Accept-Encoding` header defined in the current profile
* `Spoof Accepted Language` - Uses the `Accept-Language` header defined in the current profile.(US english only for now)


### Test headers

You can test headers at http://pgl.yoyo.org/http/browser-headers.php

## Options Tab 

* `Time zone spoofing (UTC)` - Spoof the date and time zone. 

    * `Default` - do not spoof the date and time zone

    * `Random` - Choose a random timezone offset and adjust the date accordingly
    
    * `Specific Offset` - Choose a specific timezone offset . eg `-12:00` or `+04:30` etc.

    Time zone offsets obtained from https://en.wikipedia.org/wiki/Time_zone#List_of_UTC_offsets  
    
    You can test it at http://browserspy.dk/date.php

* `Screen size spoofing` - Spoof the screen and window dimensions including color depth & pixel depth.
    
    * `Default` - do not spoof the window and screen values , color depth or pixel depth
    
    * `Random` - Choose one of the common screen sizes at random per request  (color and pixel depth defined by profile)

    * `Profile` - Choose one of the screen sizes defined in the profile at random per request  (color and pixel depth defined by profile)
    
    * `WidthxHeight` - Choose a specific screen size (color and pixel depth defined by profile)

    Screen sizes obtained from https://en.wikipedia.org/wiki/Display_resolution#Computer_monitors
    
    You can test it at http://browserspy.dk/screen.php

* `Protect window.name` - Prevents window.name from being used to store information. All current web browsers can store a fairly large amount of data (2–32 MB) via JavaScript using the DOM property window.name. This data can be used instead of session cookies and is also cross-domain. The technique can be coupled with JSON/JavaScript objects to store complex sets of session variables on the client side. This can be used for tracking visitors across different websites

* `Disable canvas support` - This prevents the canvas element from working properly preventing a site from obtaining a fingerprint. Canvas fingerprinting works by exploiting the HTML5 canvas element. When a user visits a website with canvas fingerprinting, their browser is instructed to "draw" a hidden line of text or 3D graphic that is then converted to a digital token. Variations in which GPU is installed or the graphics driver cause the variations in the rendered digital token. The token can be stored and shared with advertising partners to identify users when they visit affiliated websites. A profile can be created from the user's browsing activity allowing advertisers to target advertising to the user's inferred demographics and preferences. You can test it at http://www.browserleaks.com/canvas 

* `Use standard font set` -  limits fonts to a standard set (monospace, serif, times new roman) to reduce the set of fonts available to websites. The number and type of fonts installed on your system may, under certain circumstances, strongly contribute to your unique identification. Your fonts might even be read without JavaScript! This is possible, as a website may force loading web fonts if the respective font is not installed on your local computer. If the site forbids font caching, the fonts will be reloaded on any access. You can test your fonts at http://www.browserleaks.com/fonts

* `Limit tab history to 2` - Using the attribute "history.length", a web site can see how many pages you have visited before. 

* `Disable browser and download history` - Prevent the browser from storing browsing and download history 

* `Disable browser cache` - Prevent the browser from caching resources. This can also be used to prevent etags.

* `Disable geolocation` - Disables geolocation API. The W3C Geolocation API provides a simple, high-level JavaScript API to allow web sites to request location information — primarily latitude and longitude coordinates — from web browsers, whether on a mobile phone or a laptop computer or any other Web-capable device. The API itself is agnostic to how the browser or device determines the current location: a phone or other mobile device might use a Global Positioning System (GPS) receiver, while a laptop's location might be triangulated from nearby Wi-Fi networks or inferred from its IP address. you can test it at http://www.browserleaks.com/geo

* `Disable link prefetching` - Link prefetching is a browser mechanism, which utilizes browser idle time to download or prefetch documents that the user might visit in the near future. A web page provides a set of prefetching hints to the browser, and after the browser is finished loading the page, it begins silently prefetching specified documents and stores them in its cache. When the user visits one of the prefetched documents, it can be served up quickly out of the browser's cache. 

    Along with the referral and URL-following implications, prefetching will generally cause the cookies of the prefetched site to be accessed. (For example, if you google amazon, the google results page will prefetch www.amazon.com, causing amazon cookies to be sent back and forth. 

    Read more at  https://developer.mozilla.org/en-US/docs/Web/HTTP/Link_prefetching_FAQ


* `Disable DNS prefetching` - Disables DNS prefetching. This is a feature by which Firefox proactively performs domain name resolution on both links that the user may choose to follow as well as URLs for items referenced by the document, including images, CSS, JavaScript, and so forth.

    From a security point of view, the negative aspect of DNS prefetching is the large number of DNS queries it induces, which may give helpful information to an attacker for the development of potential attacks.
For instance, it is possible to imagine a malicious website that tracks users through links to specific domains within HTML pages, and by observing the DNS resolution requests made by the browser for these domains.


* `Disable webGL` - This disables webGL support. WebGL provides a Javascript API for rendering 3D graphics in a canvas element. It may be used to fingerprint the performance of your computer graphics. You can test it at http://www.browserleaks.com/webgl

* `Disable webRTC` - Disable webRTC. WebRTC can be used to get the local IP of your machine. You can test it at http://www.browserleaks.com/webrtc

* `Disable pdfjs` - Disable firefox's built in pdf reader if you would rather not have firefox open PDF's.

* `Disable search suggestions` - Prevent firefox from sending queries as you type them.


## Whitelist Tab

For whitelist usage please see the [Whitelist usage](https://github.com/dillbyrne/random-agent-spoofer/wiki/Whitelist-usage)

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
