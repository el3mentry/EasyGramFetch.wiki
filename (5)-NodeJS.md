# Description:

This server acts as a middleware to send information from apache web server to the python server (flask-server) to enable scraping and sending the contents to discord.

This end works by listening to a particular port 1337 (default), that receives the information from port 443 (default for HTTPS) where instagram sends the information on receiving a message. It parses those information and sends the senderID, URL (in text form) to the running python server.

The python server thus handles afterwards.


# Recommended Programs (Optional):

1. A multiplexer program like [tmux](https://github.com/tmux/tmux/wiki) is recommended.

2. With this, you can create two separate panes and keep each of the server running under a single tmux instance.


# Setup:

1. Make sure you have NodeJS (recommended: [binaries](https://github.com/nodesource/distributions)).

2. After traversing into this directory, run the following command to install the dependencies.

        $ npm install


# Usage:

1. Make sure you are inside this particular directory and you've also performed the setup completely.

2. Run the below command to start the node server:
        
        $ node index.js


Your server must be running by now, and it must run forever since this is a dependency that preprocesses the instagram sent information before sending them to the python server for scraping. 