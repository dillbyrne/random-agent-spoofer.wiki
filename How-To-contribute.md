In addition to code or donations there are easy non technical ways to contribute. If you notice a browser profile missing or you would like to provide an updated version you can do so using the information below.

At this time the addon only sends a spoof language header for US english. This was chosen as it was the most common language on the internet. I do wish to add more but in order to do so I need to have an example of how each browser handles that language. Some only send the exact language , some send the language and have another language as a fallback. I have provided instructions below on how to help with this. 

## Information Needed for a Browser Profile

You can obtain the information needed for a browser profile by visiting the following links
the device name and model.

http://browserspy.dk/browser.php to get the general profile

http://browserspy.dk/accept.php to get the headers 

http://browserspy.dk/screen.php to get the screen information

You can open an issue if one such as https://github.com/dillbyrne/random-agent-spoofer/issues/96 is closed and add the profile info and I will add it.


## Adding support for more than one language

For this step  I need to see how every browser profile sends your language header. What you can do to help is send me the output of http://browserspy.dk/accept.php for each browser you can find. Be sure to download the version of the browser for your language/region. One browser of each kind will be enough.
You can add the information to https://github.com/dillbyrne/random-agent-spoofer/issues/67


## Improving the date spoofing support

If you could send me the output of http://browserspy.dk/date.php it will help with research on spoofing the date and time strings. Ideally I would like to have the date spoofing set to match the language. so it will look more realistic.


