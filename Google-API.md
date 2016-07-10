## Create Project and Get Google+ OAuth API Key

1. Visit <https://console.developers.google.com/> and login with your Google account.
2. Create a new project. Note: create different projects for production and test server.
3. In API manager, enable Google+ API, so you can use OAuth 2.0.
4. Create OAuth API key and secret. It is different from simple API key, which do not require a secret. You also need to define callback URL, otherwise you get 400 errors.
5. Copy the API key and secret and write to `.env` file as **GOOGLE_API_KEY** and **GOOGLE_API_SECRET**.
6. Fill more OAuth information is suggested. These information will be shown to users when they are redirected by Google.

![Imgur](http://i.imgur.com/CSRJuUZ.png)

## Google+ ID

Through Google+ API, you get user's Google+ ID. It is a very long integer, even much longer than BIGINT in MySQL. So we have to store it as varchar(255).

These IDs are not not always small integers. Though Facebook and Twitter still have small numeric IDs.

We do not treat them as numbers. We do not compare their value large or small. We only use them as keys to find user. It is much like what we do to email address. So using VARCHAR is absolutely okay. And VARCHAR is long enough to store any of those IDs.

## Google Analytics

<https://analytics.google.com/>

## Google Search Console

<https://www.google.com/webmasters/>
