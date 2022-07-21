Welcome to the EasyGramFetch wiki!

This project was designed to make downloading and storing any type of Instagram media file easy and convinient.

### The three layers of the project:


**Messenger Webhook**

This runs on a node.js server. An endpoint will receive webhook events from the Messenger Platform through POST requests, checks the request is a webhook event, then parses the message. Following that it sends the required data to the scraping server running on the 5000 port through another POST request.


**Scraping**

The scraper runs on a Flask server. It receives the information from permalinks of the media files from the node.js server. The Flask server employs Playwright headless server to scrape media objects. The scraped source url of the media objects are then converted to a file.

Scraping is supported on the following media types - Single Posts, Carousel Posts, Reels, Videos, Stories.


**Discord Webhook**

The file is sent to Discord Text Channels using Webhook URLs.

