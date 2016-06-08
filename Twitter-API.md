## Create Twitter App

1. Visit https://apps.twitter.com/ and login with your Twitter account.
2. Create a new app. Note: create different apps for production and test server.
3. Open the app manager, click **Keys and Access Token** tab.
4. **Consumer Key (API Key)** is **TWITTER_API_KEY** and **Consumer Secret (API Secret)** is **TWITTER_API_SECRET**.
5. Save the key and secret to `.env` file.
6. Fill more information in **Settings** tab. Callback URL is required otherwise you get 400 errors.

![Imgur](http://i.imgur.com/V2lrgJol.png)

## Get User Email

By default, Twitter OAuth doesn't return an email. You can require this extra permission by their support service. See <http://stackoverflow.com/questions/22627083/can-we-get-email-id-from-twitter-oauth-api>.