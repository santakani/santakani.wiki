## Create Project and Get API Key

1. Visit <https://console.developers.google.com/> and login with your Google account.
2. Create a new project. Note: create different projects for production and test server.
3. In API manager, enable Google+ API, so you can use OAuth 2.0.
4. Create OAuth API key and secret. It is different from simple API key, which do not require a secret. You also need to define callback URL, otherwise you get 400 errors.
5. Copy the API key and secret and write to `.env` file as **GOOGLE_API_KEY** and **GOOGLE_API_SECRET**.
6. Fill more OAuth information is suggested. These information will be shown to users when they are redirected by Google.

![Imgur](http://i.imgur.com/CSRJuUZ.png)