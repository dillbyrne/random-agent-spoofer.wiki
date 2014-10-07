## Enabling the Whitelist
Since the whitelist will add to page load times. (times can vary depending on the size of the list). An option is provided for user to disable the whitelist so that the checks can be skipped and page load time is not affected.

The whitelist is disabled by default and the user must explicitly enable it using a checkbox on the whitelist tab. 


## Whitelist Validation

The whitelist currently uses a JSON format that is validated in realtime. A green border means the json is valid and has been loaded into the addon. A red border means the json is invalid and the last known valid configuration will be used for requests. Note that if an invalid entry was entered and the panel was hidden ( if the user clicked outside the addon) then when the whitelist panel is presented again it will show the last valid state to the user.

![Example whitelist validation](https://cloud.githubusercontent.com/assets/2903711/4543487/bf8f7fd6-4e2b-11e4-92fe-fab6cd24d3fa.png)

## Whitelist Caveats

There are a few caveats to using the whitelist functionality in RAS. 

The whitelist must contain a whitelist parent object. See [examples](https://github.com/dillbyrne/random-agent-spoofer/wiki/Whitelist-Usage#examples)

**The whitelist is supposed to be used for problematic sites**. While I have tested it with a couple of hundered entries. It is not recommended to use lots of entries as it will slow down page load times simply due to all the checking that has to be done to make it work as intended. This should not be a problem as most users should not have _that_ many problematic sites and if they do perhaps RAS is not the tool for them. I say this because when a site is whitelisted it will use the specified whitelisted profile and will therefore not benefit from the regular profile changes.

The whitelisted profile can be configured by user, but it is shared for all whitelisted sites to ensure a compatible fallback. **I will not be making an option to specify a profile per site**

## Whitelist Profile

The whitelist browser profile will be used for all URLs in the whitelist instead of the currently spoofed profile.

The user can specify a whitelist using a dropdown item on the whitelist tab.
![Whitelist profile 1](https://cloud.githubusercontent.com/assets/2903711/4543488/bfa797f6-4e2b-11e4-9b52-4c025bea6f70.png)

![whitelist profile 2](https://cloud.githubusercontent.com/assets/2903711/4543490/bff0b300-4e2b-11e4-8ed0-09b20b321280.png)

the profile options are 

* UserAgent
* AppCodeName
* AppName
* Appversion
* Platform
* Vendor
* VendorSub
* OsCpu
* Accept Defaults Header
* Accept Encoding Header
* Accept Language Header

When support for this feature becomes available it will use the latest windows version of firefox for the default values of the whitelisted profile which can then be changed by the user.

## Adding URLs

A whitelist entry must contain a url. The URL can be a subdomain like mail.google.com or a base domain like google.com or a full URL google.com/only_match_this_exact_url. You don't need to include www or http(s) in the whitelist url. RAS will check if the whitelist URL string is in the whitelist. For best results and protections by RAS specify only what you need.

## URL options 

In addition to specifying urls in the whitelist. Options can be added to each entry to customize how it handles certain headers and javascript options. These options will not work without a specified url for the site in question. The options take the form of

`"optionname":true` 

you do not need to specify false if you do not want the option whitelisted for the site.

So far it has the following options. The options listed are the names to use in the whitelist 

### Header Options
* `referer` - It will send the referer header to the site if you have referers otherwise blocked
* `xff` - It will not send the  X-Forwarded-For header if you have set to send it otherwise
* `via` - It will not send the Via header if you have set to send it otherwise
* `ifnonematch` - It will not send the If-None-Match header if you have set it to send it otherwise

### Javascript Options
* `windowName` - It will disable window.name protection on the site if you have it set otherwise
* `canvas` - It will allow canvas support if you have it disabled otherwise.
* `screen` - It will not spoof the screen and window dimensions if set
* `date` - It will not spoof the date and timezone offsets if set (Note Date spoofing still needs to be implemented)

## Examples

In addition to the whitelist browser profile being used for the sites below the following options will be applied  

* On youtube.com - Canvas support will be permitted (if it is blocked)
* On site.example.com/index.php - The If-None-Match header will not be sent (if it is set to send otherwise)
* On site.co.uk - The Referer header will be allowed (if it set otherwise). The X-Forwarded-For header will not be sent and the Via header will not be sent (if they are set to send otherwise), The window.name protection will not be injected into the site.

```
{
    "whitelist": [
        {"url": "mail.google.com"}, 
        {"url": "youtube.com","canvas": true},
        {"url": "site.example.com/index.php","ifnonematch": true} 
        {"url": "site.co.uk","referer": true,"windowName":true,"xff":true,"via":true} 
    ]
}
```
