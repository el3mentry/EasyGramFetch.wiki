# Recommendation:

It is recommended to start the server instance inside a tmux instance before running the server. This will make sure your server will keep running in the background.


# Description:

This is the main server which is responsible for receiving the processed information sent from node-server and further process them to get the files required to send to discord after scraping.

This server runs at its default port (PORT: 5000) and listens for any incoming requests at its `/scrape` endpoint. After receiving the information, it tries to fetch/scrape the valuable media files from instagram and prepares them to send to discord. It uses a bot account that generally receives the link of the media for login and scraping down the medias. The credentials of this account must be present in a `.env` file that you have to create. To know the format of `.env`, follow the `.env Setup steps`.

The server can scrape media from the following types:
1. Reels.
2. Carousels (Collection of medias).
3. Posts (Images).
4. Videos.
5. Stories.

It tries to get the link of these types of medias, downloads them and prepares them to into a proper sending format that discord will accept. A discord text channel Webhook is required to successfully perform this step where your media's will get sent. The channel webhook will be present inside the `.env` file also.


# Setup:

1. Make sure you have `Python3`, `Pip` and `venv` installed.

2. Traverse into the flask-server directory. 

3. Create a virtual environment for python and activate it.

        $ python3 -m venv virtualenv
        $ source virtualenv/bin/activate

4. Then install the requirements.txt using the below mentioned command:

        $ python3 -m pip install -r requirements.txt

5. By now playwright should have been installed. Type again the commands to install the further dependencies:

        $ playwright install
        $ playwright install-deps

6. Run the below command to run the server. (reminder: Use a tmux instance):

        $ python3 server.py


Executing the above command will start a http server listening at the PORT 5000. Make sure the port is already not occupied by any other program. If it is, either terminate the program, or make changes in the flask-server/server.py file. Also make sure the server keeps on running forever just like the node-server. A multiplexer program like [tmux](https://github.com/tmux/tmux/wiki) is recommended.


# .env Setup:

1. Create a file named `.env` inside the flask-server directory.

2. Put the credentials of the instagram account to use to scrape:

        USERNAME=<SampleAccountUsername>
        PASSWORD=<SampleAccountPassword>

3. For putting senderid mapped with discord webhook:

        <senderid>=<discord_webhook>


**Note**: To have multiple mappings of sender id and discord webhooks, just append it to the end of the file.