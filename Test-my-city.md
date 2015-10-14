The applet fetches data from the [Yahoo! Weather API](https://developer.yahoo.com/weather/).  To test your location, paste this link ([ref](https://github.com/mockturtl/cinnamon-weather/blob/d89d79a82015f2541496459db24d9d7d3bdd7f25/applet.js#L788)) in a browser, replacing `{WOEID}` with your location code:

`http://query.yahooapis.com/v1/public/yql?format=json&q=select%20*%20from%20feednormalizer%20where%20url=%22http://xml.weather.yahoo.com/forecastrss/{WOEID}_c.xml%22`


