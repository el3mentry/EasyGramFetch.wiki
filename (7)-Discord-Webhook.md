EasyGramFetch uses https://github.com/lovvskillz/python-discord-webhook for executing Discord Webhooks.

The readme for the above project is enough to use the Discord Webhook functionality.

Also use Discohook https://discohook.org/ for further webhook testing.


***

This projects also includes a functionality to post distinctively on different text channels according to the 'sender id' received from the webhook.
So, in the manner it is setup - if person 'A' sends a permalink, then the media file will be posted on the 'A' discord channel and the same will happen with a 'B' and a 'C'.
This will obviously require addional setup of associating each 'sender id' required to it's very own discord webhook url in the .env file.
