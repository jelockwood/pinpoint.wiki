# macOS 14.3.1 or earlier

1. A Mac with a working and enabled WiFi interface
1. A working Internet connection
1. A Google API account as documented here - [Google APIs](https://github.com/jelockwood/pinpoint/wiki/Google-APIs)
1. Version 3.0 or later of pinpoint


# macOS 14.4 or later

1. A Mac with a working and enabled WiFi interface
1. A working Internet connection
1. A Google API account as documented here - [Google APIs](https://github.com/jelockwood/pinpoint/wiki/Google-APIs)
1. Version 3.3 or later of pinpoint
1. Location Services to be enabled
1. Python3 to be installed with the Pyobjc and CoreWLAN frameworks also installed for that Python (it is strongly recommended to use the MacAdmins copy of Python3 which is pre-built and has all these requirements.)
1. The above copy of Python needs permission granted to use Location Services in Privacy & Security in System Preferences

## Additional Information

Note: My script as written assumes you follow my recommendation and use the MacAdmins Python3, however if you edit my pinpoint_scan.py script and modify the 'Shebang' line to point to a different Python3 installation and as long as that has all the required Python frameworks then it should still work. Any such change will need to be repeated if/when you update your installed copy of pinpoint.

It can be downloaded via the following link or as mentioned below via my AutoPkg recipe.

[MacAdmins Python3](https://github.com/macadmins/python/releases)

I have via my separate AutoPkg recipe repo provided AutoPkg recipes for automating the download of both the latest version of my Pinpoint installer pkg and the MacAdmins Python3 installer pkg. I use this via the Munki aka Managed Software Center project to automate installing pinpoint. You can optionally in Munki define a 'requires' entry so that when Munki installs pinpoint it automatically also knows it needs to first install the MacAdmins Python3 installer.

With macOS Sonoma 14.4 Apple have made a change that has 'deprecated' the Apple airport binary so it no longer functions. This binary was utilised by the pinpoint script. Apple have additionally changed the behaviour of CoreWLAN so that Location Services have to be enabled and authorised in order for an app or script to retrieve the list of SSID names.

I have written a replacement for the Apple airport binary in Python3 - hence the new requirement to have Python3 installed. This Python script will be installed by the pinpoint installer pkg but will _not_ install the MacAdmins Python3 installer itself. Hence the need to also separately install the MacAdmins authored Python3 pkg.