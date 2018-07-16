pinpoint has been designed to also be able to act as a JAMF JSS extension attribute. pinpoint when used in this mode will return a Google map URL which will then be stored as an extension attribute for the matching Mac computer record in JSS. You can thin of this as being equivalent to Apple's 'Find my Mac'.

In order to use pintpoint to populate an extension attribute you need to create the extension attribute as per the picture below.

![](https://github.com/jelockwood/pinpoint/blob/master/support_files/extension_attribute.png)

You then need to paste in the pinpoint.sh script in to the script box.