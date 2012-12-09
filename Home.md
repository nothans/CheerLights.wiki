## CheerLights API

CheerLights uses the [TweetControl App](http://community.thingspeak.com/documentation/apps/tweetcontrol/) from [ThingSpeak](https://www.thingspeak.com/) to listen to Twitter for the keyword "cheerlights" in real-time. When a tweet matches, TweetControl updates the CheerLights ThingSpeak Channel with the last command received.

### CheerLights Last Command Received

* http://api.thingspeak.com/channels/1417/field/1/last.json
* http://api.thingspeak.com/channels/1417/field/1/last.xml
* http://api.thingspeak.com/channels/1417/field/1/last.txt

You would use "last.txt" if you didn't want to parse JSON or XML on your controller.

### Full CheerLights ThingSpeak Channel Feed

* http://api.thingspeak.com/channels/1417/feed.json
* http://api.thingspeak.com/channels/1417/feed.xml
* http://api.thingspeak.com/channels/1417/feed.csv