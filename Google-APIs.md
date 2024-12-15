pinpoint uses at least one and optionally up to three Google APIs, these are as follows -

1. Google Geolocation API - compulsory, this uses a list of WiFi BSSIDs to find your latitude and longitude
2. Google Geocode API - optional, this uses the latitude and longitude and looks up the matching street address, this is referred to as a 'reverse' Geocode lookup
3. Google Elevation API - optional, this uses the latitude and longitude and lookups the matching elevation aka altitude of your location

pinpoint defaults to using both the compulsory Geolocation API and the optional Geocode API. As standard pinpoint does not use the Elevation API and hence will default to returning an altitude of zero metres.

You need to have a Google account and via this account enable the above APIs. The first link will let you search for and enable the above APIs

[Google APIs library](https://console.developers.google.com/apis/library)

All three APIs are in the Maps category and the Places sub-category. You will need to create a 'project' to which your activated APIs and API keys are linked. Once you have created a project select it as per Image1 below and then add the API as per Image1 and Image2.

![Image1](https://github.com/jelockwood/pinpoint/blob/master/support_files/google-api1.png)

![Image2](https://github.com/jelockwood/pinpoint/blob/master/support_files/google-api2.png)

Warning! Use of these APIs used to be possible free of charge, it is now as of July 16th 2018 a billable service, however as far as I can see you do get a free $200 credit per month as described [here](https://cloud.google.com/maps-platform/pricing/). Therefore as long as your usage is low enough you should not incur any costs. You should also be able to set a usage cap on your project to prevent exceeding this free credit level. Unfortunately you cannot set a usage cap at a monthly level to match the $200 credit, you instead have to set a daily usage limit, this will depend on how many APIs you chose to use, how many devices you have and how many hours per day they operate, however the total number of API calls per month that would equate to the free credit of $200 is 40,000. Non profit organisations may be able to enrol as not for profit and get free credits to use these Maps APIs. See - https://support.google.com/nonprofits/answer/3367237?hl=en-GB

If you set your usage limits low enough this should be sufficient both for testing and for home i.e. personal use to track your own computers.

1. [Geolocation API billing information](https://developers.google.com/maps/billing/understanding-cost-of-use?hl=en_GB#geolocation)
2. [Geocoding API billing information](https://developers.google.com/maps/billing/understanding-cost-of-use?hl=en_GB#geocoding)
3. [Elevation API billing information](https://developers.google.com/maps/billing/understanding-cost-of-use?hl=en_GB#elevation)

The pinpoint launchdaemon is set to run a query very hour, if you only used the compulsory Geolocation API then this would be a potential 24 API calls per device per day. In reality an averagely used computer would not be turned on all day long so you could potentially expect an average use of 12 cycles. If you used all three APIs this would amount to 36 API calls per device per day. Again you may or may not expect usage on weekends or holidays.

1. [Getting a Geolocation API key](https://developers.google.com/maps/documentation/geolocation/get-api-key)
2. [Getting a Geocoding API key](https://developers.google.com/maps/documentation/geocoding/get-api-key)
3. [Getting an Elevation API key](https://developers.google.com/maps/documentation/elevation/get-api-key)

Note: You can and indeed I strongly recommend you do use the same API key for all three APIs. My pinpoint is only designed to use a single API key.

## UPDATE 
As of March 2025 Google are changing their API usage criteria and this may mean users are more likely to exceed the 'free' use threshold and incur costs. Pinpoint now includes two optional features to help avoid this, the first is a set of changes provided by Ofir Gal which compare the latest SSID list with the previous SSID list and if changes are considered minimal then the changes will not call the Google APIs to do new lookups, these changes are activated by the 'optimise' option. The second change is the use of an optional web-served text document listing known and trusted SSIDs, if your device is connected to one of these then it is assumed your location is already known i.e. you are in your office and again the Google APIs are not called.

For information about the new Google charges that will be introduced in March 2025 see this [link](https://mapsplatform.google.com/pricing-calculator/?utm_medium=MSA&utm_source=GMP_Billing_Admin&utm_campaign=Dec_24&utm_content=Calculator).