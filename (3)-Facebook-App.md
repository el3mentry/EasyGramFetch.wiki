A person sends a message to your business Page account while logged in to Facebook or Instagram. Your business Page will handle the person's message.

To receive messages and other events sent by Instagram users, the app should enable webhooks integration so that when a person sends your business Page a message, a webhook is triggered.
Meta Webhooks are real-time notifications that allow you to get information about messages sent to your business Page without having to make calls to the Meta social graph which could result in rate limiting.

### How to setup Webhooks for an Instagram account and use it to receive messages from people:

https://developers.facebook.com/docs/messenger-platform/instagram/sample-experience

[_Read the section where the "Requirements to deploy an Instagram app" is listed. Follow the article further to create a sample webhook connection._]

https://developers.facebook.com/docs/messenger-platform/webhooks

[_Follow the entire article to successfully implement Webhooks in your VM._]

## Access Requirements:

**Advanced & Standard Access**

There are two access levels for apps for business Pages or Instagram Professional accounts, Standard Access and Advanced Access. Standard Access is the default access level when you first register your app with Meta. Standard Access allows you to get data for people who have a Role on your app, such as a developer, tester, or administrator, or a Role on a business Page or Instagram Professional account that has claimed the app.
Advanced Access allows your app to get data for people who use your app but do not have a Role on your app or a Role on the business Page or Instagram Professional account that claimed the app.

**How to get Advanced Access?**

You must complete App Review and Business Verification if your app will be used by app users who do not have a Role on the app itself, or a Role in a Business that has claimed the app.