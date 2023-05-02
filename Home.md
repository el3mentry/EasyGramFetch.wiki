Welcome to the EasyGramFetch wiki!

EasyGramFetch is designed to make downloading & storing any type of Instagram media entity easy and convenient. Download any type of Instagram post by **simply using the share / direct** buttom (available in every type of post) , to share the post to an instagram account which will be used to trigger a webhook in a virtual server. The server will receive the post, retreive the permalink from the post, scrape the source URL from the permalink, download the file and then use Discord webhook to send & store the file in a discord channel.

# The three layers of the project:

### Instgram Webhook integration

A virtual server (which accepts POST requests from Instagram) runs a NodeJS server on the default 1337 port. The NodeJS server consists of an endpoint ‘/webhook’ that will get any incoming requests from IG in json serialised form, which will contain the IG media post object.

The endpoint receives webhook events from the IG platform through POST requests and it parses the received object to obtain the URL. Following that it sends the required data (permalink, senderid) to the scraping server through a POST request.



### Scraping

The scraper runs on a Flask server on the 5000 port. It receives the permalink contained in the message, from the node.js server. The Flask server employs Playwright headless browser to scrape media objects from source URLs. The scraped media object is then converted to a file.

Scraping is supported on the following media types - Single Posts, Carousel Posts, Reels, Videos, Stories.

In order to scrape the content, the link which was provided by the nodejs server would be appended with “/?__a=1&__d=dis”. This will provide the JSON content which further provides the source links that Instagram uses to show its contents.

NOTE: the above endpoint that returns URLs in JSON format does not need a login state in Local but it needs it in a Server instance.

### Discord Webhook

The file is sent to Discord Text Channel using Webhook URL of a channel. The limit of the file size sent to Discord channel is 25 Megabytes.


***

# File Summary:

### node-server : 

* **index.js** (execution point) : 
This file is the entry point of nodejs server. The ‘npm start’ command executes the script under package.json that fires this file and starts up the server at port 1337.

* **getURLFromMessageEntry.js** :
File that acts as a bridge between getURLFromPost.js and index.js (the execution entry). Receives Instagram Body object that consists of the information required to trigger.

* **getURLFromPost.js** :
File consisting of the logic that is required to get the url of the post which was sent to the business account. The `scrapeURLFromPost` function automates the behaviour of opening and clicking a single post in the exact way a human does. By this, the post gets loaded and gets the url of the post which gets sent to the python server afterwards.

* **getSenderID.js** :
This file is used to print the senderID for a particular user in the console. User sends a request to the instagram account, which triggers the webhook to send the request and its related data to the virtual server endpoint.

* **package.json and package-json.lock** : 
File consisting the dependencies that need to run the ‘index.js’ file. To install the dependencies, execute ‘npm install’


### flask-server : 

* **server.py** (execution point) : 
Entrypoint of flask server.

* **scrape.py** : 
This file is responsible for using playwright, logging into a bot Instagram account, saving the cookies of login information for its further usage, getting the post url, appending it with “?__a=1&d=dis”, receiving the json content and then sending it to parse.py` for the extracting source URLs of the media.

* **parse.py** : 
This file generally works on the json data that it gets from 'scrape.py'. This file tries to fetch the source urls where the media are hosted. The most important function is ‘parse_urls_in_json’ because it first scrapes the image source urls, then if not found, it goes for the video and at the end, it tries to get the carousel contents. It returns a list to the caller function with a list.

* **discord.py** : 
File consists of a function ‘send_to_discord’ that handles sending the content to discord using a specific channel’s webhook.

* **file.py** : 
This file is responsible for downloading the media file in the directory. The most important function in this file is ‘download_send_remove’ because it first temporarily downloads the files, compresses the file if it's needed, sends the file to discord and removes the temporarily downloaded file from the server.

* **video_compressor.py**  : 
This file is responsible for video compression using ffmpeg.

* **requirements.txt** : 
File with all the requirements for the flask server.
