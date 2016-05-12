The applet fetches data from the [Yahoo! Weather API][yahoo].  To test your location, paste this link ([ref][src]) in a browser, replacing `{WOEID}` with your [location code][woeid]:

`http://query.yahooapis.com/v1/public/yql?format=json&q=select * from weather.forecast where woeid="{WOEID}" and u="c"`

[src]: https://github.com/mockturtl/cinnamon-weather/blob/d89d79a82015f2541496459db24d9d7d3bdd7f25/applet.js#L788
[yahoo]: https://developer.yahoo.com/weather/
[woeid]: http://woeid.rosselliot.co.nz/

At this time, `https` does not work for all locations.