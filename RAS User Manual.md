## Installation

To install the addon please see the [installation instructions](https://github.com/dillbyrne/random-agent-spoofer/wiki/Installation-instructions). Once installed the added is enabled by default. This means that both profile spoofing and extras options are applied. If toggled off then nothing is applied. A blue icon is shown when RAS is enabled and A black icon is shown when it is disabled.

**Note: This should only be used if you want to fully disable the addon. If you wish to disable profile spoofing then select the default profile**


 There are 2 ways to toggle the RAS state. The context menu of the mouse or `Enable RAS` option on the `Profile` tab. 

## What is a profile ?

As profile will be mentioned quite a lot I will explain what a profile is.

A profile is a set of browser attributes and accept header values that RAS reads and applies to firefox. These values are taken from real browsers so they match the real thing.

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

## Context Menu Options

![RAS Context Menu](https://cloud.githubusercontent.com/assets/2903711/5455405/1baa2788-8533-11e4-94ad-ac515c7df89b.png)

The context menu options are a subset of those on the `Profile tab` which are explained below. When a specific profile is selected using the `Profile Tab` the context menu will show all grey icons denoting not selected for the `Default`, `Random All` and `Random Desktop` options.

## Tabs
There are 4 tabs

* `Profile Tab` - This allows setting the current browser profile and toggling the addon state

![RAS profile tab](https://cloud.githubusercontent.com/assets/2903711/5453513/88d70140-8520-11e4-9b92-8a95009b112f.png)

* `Headers Tab` - This allows setting of spoofing header options

![RAS headers tab](https://cloud.githubusercontent.com/assets/2903711/5453515/89323862-8520-11e4-9453-2d7512d67078.png)

* `Extras Tab` - This allows setting of extra privacy options such as canvas blocking, screen spoofing, etc

![RAS extras tab](https://cloud.githubusercontent.com/assets/2903711/5453516/89359926-8520-11e4-9949-a7e5908df1cb.png)

* `Whitelist Tab` - This allows specifying a whitelist profile and sites for which it is applied.

![RAS whitelist tab](https://cloud.githubusercontent.com/assets/2903711/5453514/88ee1786-8520-11e4-8c37-6174b19234e7.png)


## Profile Tab Options

* `Default` - Use the default browser profile. Your real firefox version and platform and the default accept headers. This is the default option when the addon is installed.

* `Random (All)` - Choose a random profile from all the available profiles in the list 

* `Random (Desktop)` - Choose a random profile from all the available desktop profiles in the list. This will ignore any non desktop profile. 

* `Change profile on random time interval` - rotates random profiles on a timer. A random profile option must be selected  in addition to a time for this to be activated. 
    *  `No Timer` - Do not use a timer. If a random profile option is selected and no timer has been selected then the a random profile will be chosen once per session every time the browser is started. 
    
    * `Per Request` - Change the profile for every http request made made by the browser. This includes requests made by sites to third parties too. As a result users of this option will see many profile changes.

    * `Random` - This chooses a random number of minutes from 1 minute (the minimum) to 60 minutes (the maximum) and the profile is changed after that time has expired.
    
    * `1 Min` - Change the profile after 1 minute of time has passed.

    * `5 Mins` - Change the profile after 5 minutes of time has passed.

    * `10 Mins` - Change the profile after 10 minutes of time has passed.

    * `20 Mins` - Change the profile after 20 minutes of time has passed.

    * `30 Mins` - Change the profile after 30 minutes of time has passed.

    * `40 Mins` - Change the profile after 40 minutes of time has passed.

    * `50 Mins` - Change the profile after 50 minutes of time has passed.

    * `60 Min` - Change the profile after 60 minutes of time has passed.

* `Show Notifications` - Show a notification when a profile has changed. Enabled by default. An example of a notification can be seen below.

![RAS example notification](https://cloud.githubusercontent.com/assets/2903711/5455038/db00fc82-852f-11e4-9a3a-05d76f3ee193.png)

* `Enable RAS` - This option allows setting if RAS is enabled or not. Changing this option will also change the icon and corresponding context menu entry. **Note: This should only be used if you want to fully disable the addon. If you wish to disable profile spoofing then select the default profile**

### Specific Browser Profiles

![RAS expanded browser list](https://cloud.githubusercontent.com/assets/2903711/5455148/d91c65c2-8530-11e4-8b84-d62efba0c8fa.png)

The addon contains a list of profiles each of which can be specifically selected by expanding the platform option such as `Mac Browsers` and selecting the specific browser you would like. When a specific browser has been selected any timers in progress are cancelled so the profile will not change from the specific choice until the user selects a new one or a random option.

`Exclude` - Beside each profile entry there is an option to exclude it from the random selection. This means that if checked that profile will never be selected at random. 



## Headers Tab Options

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

### Accept Header Options

The accept headers are enabled by default. This means that each of the headers will be used when a profile is selected. The header values are defined in the profile and match that profile. 

**Note: It is highly recommended to leave these enabled so the headers sent by your browser match the rest of the profile. If you disable these you will stand out if using a non firefox profile as the headers will not match**

* `Spoof Accepted Documents` - Uses the `Accept` header defined in the current profile
* `Spoof Accepted Encodings` - Uses the `Accept-Encoding` header defined in the current profile
* `Spoof Accepted Language` - Uses the `Accept-Language` header defined in the current profile.(US english only for now)


### Test headers

You can test headers at http://pgl.yoyo.org/http/browser-headers.php

## Extras Tab Options

TODO

## Whitelist Tab Options

TODO