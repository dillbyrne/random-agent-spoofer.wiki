## Methods of installation

There are 3 ways to get and install the addon.

1. Install a limited version from the [Mozilla Addons site](https://addons.mozilla.org/en-US/firefox/addon/random-agent-spoofer/) . It is limited in order to comply with AMO policy.

2. Install the latest full version [released on github](https://github.com/dillbyrne/random-agent-spoofer/releases/latest) click the **random-agent-spoofer.xpi** link

3. Download the source and use the Addon SDK to make an xpi file and open that file from the browser.


Options 1 & 2 are straight forward. Option 3 will require a bit more work as you will see below. If you followed steps 1 or 2 then you should have the addon installed and you can ignore the rest of this guide. 

## Obtaining the Addon SDK

First you will need to [download and install the Mozilla Addon SDK](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/jpm).

## Obtaining the RAS source

Next you will need to obtain the Random Agent Spoofer source code. This can be done using git or downloaded as a tar.gz file or as a zip file. It is recommended to use the source from the [latest release](https://github.com/dillbyrne/random-agent-spoofer/releases/latest) as they are considered stable.

If you wish to use git to obtain the source code then first ensure it is installed. See [installing git](http://git-scm.com/book/en/Getting-Started-Installing-Git) for help.

Then run `git clone https://github.com/dillbyrne/random-agent-spoofer.git`

If you downloaded the source as a zip or a tar extract it .

## Packaging as an xpi file

You should now have a folder called random-agent-spoofer containing the source code.
Using a terminal change directory to that folder

`cd /path/to/random-agent-spoofer`  note in windows you will need to replace the `/`'s with `\`'s

Now we use the addon sdk we downloaded previously to generate the xpi from the source file with the jpm tool

`jpm xpi`

## Installing the xpi file

You will now have an xpi file called jid1-AVgCeF1zoVzMjA@jetpack-x.x.x.x.xpi located in the current working directory (where x.x.x.x is the version)

You can install this in firefox by pressing `CTRL`+ `o` and navigating to the xpi file or dragging and dropping the xpi file onto firefox

