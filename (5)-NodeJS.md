# Recommendation:

It is recommended to start the server instance inside a tmux instance before running the server. This will make sure your server will keep running in the background.


# Description:

This server acts as a middleware to send information from Apache web server to the python server (flask-server) to enable scraping and sending the contents to discord.

This end works by listening to a particular port 1337 (default), that receives the information from port 443 (default for HTTPS) where Instagram sends the information on receiving a message. It parses those information and sends the Sender ID, URL (in text form) to the running python server.

The python server thus handles afterwards.


# Setup:

1. Make sure you have Node JS (recommended: [binaries](https://github.com/nodesource/distributions)).

2. After traversing into this directory, run the following command to install the dependencies.

        $ npm install


# Usage:

1. Make sure you are inside this particular directory and you've also performed the setup completely.

2. Run the below command to start the node server (reminder: use a tmux instance):
        
        $ node index.js


Your server must be running by now, and it must run forever since this is a dependency that preprocesses the instagram sent information before sending them to the python server for scraping. 