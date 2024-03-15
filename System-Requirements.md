For versions of pinpoint prior to version 3.3, system requirements consisted of a Mac equipped with a Wifi interface, the ability to run a shell script and a working Internet connection. In other words almost any Mac no matter what version of macOS it was running.

However with macOS Sonoma 14.4 Apple have made a change that has 'deprecated' the Apple airport binary so it no longer functions. This binary was utilised by the pinpoint script.

Therefore if you are running macOS Sonoma 14.4 or later new additional requirements apply. You now in addition require a suitable version of Python3 to be installed and this needs also to have the PyObjc and CoreWLAN frameworks to be installed. I therefore recommend using the pre-built version of Python3 created by the MacAdmins group as this includes all the required components and already has a pre-built installer package.

Note: My script as written assumes you follow my recommendation and use the MacAdmins Python3, however if you edit my pinpoint_scan.py script and modify the 'Shebang' line to point to a different Python3 installation and as long as that has all the required Python frameworks then it should still work. Any such change will need to be repeated if/when you update your installed copy of pinpoint.

It can be downloaded via the following link or as mentioned below via my AutoPkg recipe.

[MacAdmins Python3](https://github.com/macadmins/python/releases)

I have via my separate AutoPkg recipe repo provided AutoPkg recipes for automating the download of both the latest version of my Pinpoint installer pkg and the MacAdmins Python3 installer pkg. I use this via the Munki aka Managed Software Center project to automate installing pinpoint. You can optionally in Munki define a 'requires' entry so that when Munki installs pinpoint it automatically also knows it needs to first install the MacAdmins Python3 installer.

I have written a replacement for the Apple airport binary in Python3 - hence the new requirement to have Python3 installed. This Python script will be installed by the pinpoint installer pkg but _not_ the MacAdmins Python3 installer itself.