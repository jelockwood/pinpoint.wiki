## Introduction
pinpoint stores its configuration info in the `com.jelockwood.pinpoint` preferences domain,  `/Library/Preferences/com.jelockwood.pinpoint.plist`, however configuration profiles are also supported.

### Supported Keys

| Key | Type | Default | Description |
| --- | -------- | ------- | ----------- |
| YOUR_API_KEY | string | 'none' | API key for using the Google location service api. [Get your key here]. |
| USE_ALTITUDE | boolean | False | If set to true then pinpoint will also use the Google Elevation API to determine the altitude, if set to false it skips this and records the altitude as zero but saves on an additional API call which either prevents you exceeding your quota or reduces the cost. | 

## Sample

Here's a sample of `/Library/Preferences/com.clburlison.pinpoint.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>AddressLookupService</key>
	<string>apple</string>
	<key>CacheDir</key>
	<string>/Library/Application Support/pinpoint</string>
	<key>CheckWaitTime</key>
	<integer>1800</integer>
	<key>DisableWireless</key>
	<false>
	<key>EnableWireless</key>
	<false/>
	<key>Fallback</key>
	<false/>
	<key>GoogleApiKey</key>
	<string>none</string>
	<key>LookupService</key>
	<string>apple</string>
</dict>
</plist>

```


<!-- URLs -->
[Get your key here]: https://developers.google.com/maps/documentation/geolocation/get-api-key