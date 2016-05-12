The applet fetches data from the [Yahoo! Weather API][yahoo].  To test your location, paste this link ([ref][src]) in a browser, replacing `{WOEID}` with your [location code][woeid]:

`http://query.yahooapis.com/v1/public/yql?format=json&q=select * from weather.forecast where woeid="{WOEID}" and u="c"`

[src]: https://github.com/mockturtl/cinnamon-weather/blob/cfa617be009544ccb0a55d8dcbb0a56855a485eb/applet.js#L801
[yahoo]: https://developer.yahoo.com/weather/
[woeid]: http://woeid.rosselliot.co.nz/

At this time, `https` does not work for all locations.