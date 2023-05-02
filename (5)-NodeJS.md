# Description:

This server acts as a middleware between Apache web server and the Flask server (running using Python), to obtain the permalink of the IG media object.

This end works by listening to a particular port, 1337 (default), that receives the information from port 443 (default for HTTPS) where Instagram sends the information on receiving a message. It parses that information and sends the Sender ID, URL (in text form) to the running flask server (uses Python).


# Get SenderID of associated accounts:

1. Before executing the `index.js` file, run the `getSenderId.js` using:

        $ node getSenderId.js

2. You can send a message to the associated account that is responsible for triggering the webhook. This trigger will print out the sender Id's of the current message sender.

3. Afterwards, these senderIds will be used in the .env setup.

4. Once all necessary senderIds are fetched, hit <kbd>ctrl</kbd>+<kbd>c</kbd> to stop the running server.


# .env:

1. Create a file named .env inside the node-server directory.

2. Put the senderid & Instagram name in the following format (Please do note Instagram username and name are different things):

        <SenderID>: <IGName>

3. Put the credentials of the Instagram account to use to scrape:

         USERNAME=<SampleAccountUsername>
         PASSWORD=<SampleAccountPassword>

4. Save the file.

**Note:** If your username or password consists of `#`, then you can add `\` before that specific character to escape it. For eg: 
         
         USERNAME=<\#Cool\#Username>
         PASSWORD=<\#Cool\#Password>

# Setup:

1. Make sure you have NodeJS (recommended: [binaries](https://github.com/nodesource/distributions)).

2. After traversing into this directory, run the following command to install the dependencies.

        $ npm install

3. Install the playwright dependencies:

        $ npx playwright install 
        $ npx playwright install-deps

4. Make sure you have setup the 'dotenv' file and then run the below command to start the node server:
        
        $ node index.js


The server must be running by now, and it must run constantly since this is a dependency that pre-processes the information sent by Instagram, before sending them to the python server for scraping.

**It is recommended to start the server instance inside a tmux instance before running the server. This will make sure your server will keep running in the background.**
