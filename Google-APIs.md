pinpoint uses at least one and optionally up to three Google APIs, these are as follows -

1. Google Geolocation API - compulsory, this uses a list of WiFi BSSIDs to find your latitude and longitude
2. Google Geocode API - optional, this uses the latitude and longitude and lookups the matching street address, this is referred to as a 'reverse' Geocode lookup
3. Google Elevation API - optional, this uses the latitude and longitude and lookups the matching elevation aka altitude of your location

pinpoint defaults to using both the compulsory Geolocation API and the optional Geocode API. As standard pinpoint does not use the Elevation API and hence will default to returning an altitude of zero metres.

You need to have a Google account and via this account enable the above APIs. The first link will let you search for and enable the above APIs

https://console.developers.google.com/apis/library

All three APIs are in the Maps category and the Places sub-category. You will need to create a 'project' to which your activated APIs and API keys are linked.

Warning! Use of these APIs used to be possible free of charge, it is now as of July 16th 2018 a billable service, however as far as I can see you do get a free $200 credit per month as described [here](https://cloud.google.com/maps-platform/pricing/). Therefore as long as your usage is low enough you should not incur any costs. You should also be able to set a usage cap on your project to prevent exceeding this free credit level.

* [Geolocation API billing information](https://developers.google.com/maps/billing/understanding-cost-of-use?hl=en_GB#geolocation)
* [Geocoding API billing information](https://developers.google.com/maps/billing/understanding-cost-of-use?hl=en_GB#geocoding)
* [Elevation API billing information](https://developers.google.com/maps/billing/understanding-cost-of-use?hl=en_GB#elevation)