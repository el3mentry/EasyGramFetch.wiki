Welcome to the EasyGramFetch wiki!

EasyGramFetch is designed to make downloading & storing any type of Instagram media file easy and convinient.

### The three layers of the project:


**Messenger Webhook**

This runs on a node.js server. An endpoint receives webhook events from the IG Messenger platform through POST requests and it parses the message. Following that it sends the required data to the scraping server running on the 5000 port through another POST request.


**Scraping**

The scraper runs on a Flask server. It receives the permalink contained in the message, from the node.js server. The Flask server employs Playwright headless browser to scrape media objects from source URLs. The scraped media object is then converted to a file.

Scraping is supported on the following media types - Single Posts, Carousel Posts, Reels, Videos, Stories.


**Discord Webhook**

The file is sent to Discord Text Channel using Webhook URL of a channel.
