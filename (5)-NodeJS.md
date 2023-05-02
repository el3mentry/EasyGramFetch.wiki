# Recommendation:

It is recommended to start the server instance inside a tmux instance before running the server. This will make sure your server will keep running in the background.


# Description:

This server acts as a middleware to send information from Apache web server to the python server (flask-server) to enable scraping and sending the contents to discord.

This end works by listening to a particular port 1337 (default), that receives the information from port 443 (default for HTTPS) where Instagram sends the information on receiving a message. It parses those information and sends the Sender ID, URL (in text form) to the running python server.

The python server thus handles afterwards.


# .env Setup:

1. Create a file named .env inside the node-server directory.

2. Put the senderid and Instagram name in the following format:

        SenderID: IGName (Note: Instagram Name is not the same as your Instagram username Instagram username)...

3. Put the credentials of the Instagram account to use to scrape:

         USERNAME=SampleAccountUsername
         PASSWORD=SampleAccountPassword

  **Note:** If your username or password consists of `#`, then you can add `\` before that specific character to escape it. For eg:
          
         USERNAME=Very\#Cool\#Username
         PASSWORD=very\#Cool\#Password

4. Save the file.


# Setup:

1. Make sure you have NodeJS (recommended: [binaries](https://github.com/nodesource/distributions)).

2. After traversing into this directory, run the following command to install the dependencies.

        $ npm install

3. Install the playwright dependencies:

        $ npx playwright install 
        $ npx playwright install-deps

4. Make sure you have setup the dotenv and then run the below command to start the node server (reminder: use a tmux instance):
        
        $ node index.js


Your server must be running by now, and it must run forever since this is a dependency that pre-processes the Instagram sent information before sending them to the python server for scraping. 