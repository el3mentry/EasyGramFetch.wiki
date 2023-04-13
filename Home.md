Welcome to the EasyGramFetch wiki!

EasyGramFetch is designed to make downloading & storing any type of Instagram media file easy and convinient.

# The three layers of the project:

### Instgram Webhook integration

The server which accepts POST requests from IG runs on a node.js server on the default 1337 port. An endpoint receives webhook events from the IG platform through POST requests and it parses the message. Following that it sends the required data to the scraping server running through another POST request.

The NodeJS server consists of an endpoint ‘/webhook’ that will get any incoming requests from IG in json serialised form, which will contain the permalink of our IG media post.

### Scraping

The scraper runs on a Flask server on the 5000 port. It receives the permalink contained in the message, from the node.js server. The Flask server employs Playwright headless browser to scrape media objects from source URLs. The scraped media object is then converted to a file.

Scraping is supported on the following media types - Single Posts, Carousel Posts, Reels, Videos, Stories.

In order to scrape the content, the link which was provided by the nodejs server would be appended with “/?__a=1&__d=dis”. This will provide the JSON content which further provides the source links that Instagram uses to show its contents.

NOTE: the above endpoint that returns URLs in JSON format does not need a login state in Local but it needs it in a Server instance.

### Discord Webhook

The file is sent to Discord Text Channel using Webhook URL of a channel.


***

# File Summary:

### node-server : 

* **Index.js** (execution point) : 
This file is the entry point of nodejs server. The ‘npm start’ command executes the script under package.json that fires this file and starts up the server at port 1337.
 
* **Package.json and Package-json.lock** : 
File consisting the dependencies that need to run the ‘index.js’ file. To install the dependencies, execute ‘npm install’


### flask-server : 

* **Server.py** (execution point) : 
Entrypoint of flask server.

* **Discord.py** : 
File consists of a function ‘send_to_discord’ that handles sending the content to discord using a specific channel’s webhook.

* **File.py** : 
This file is responsible for downloading the media file in the directory. The most important function in this file is ‘download_send_remove’ because it first temporarily downloads the files, compresses the file if it's needed, sends the file to discord and removes the temporarily downloaded file from the server.

* **Parse.py** : 
This file generally works on the json data that the server gets from the “?__a=1&__d=dis” appended url. This file tries to fetch the source urls where the media are hosted. The most important function is ‘parse_urls_in_json’ because it first scrapes the image source urls, then if not found, it goes for the video and at the end, it tries to get the carousel contents. It returns a list to the caller function with a list.

* **Requirements.txt** : 
File with all the requirements for the flask server.

* **Scrape.py** : 
This file is responsible for logging into the EasyGramFetch instagram account using playwright, saves the cookies of login information for its further usage, get the post url, append it with “?__a=1&d=dis”, receive the json content and send it to parse.py for the further source urls of the media.

* **Video_Compressor.py**  : 
This file is responsible for video compression using ffmpeg.
