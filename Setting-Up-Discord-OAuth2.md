In order to set up Discord OAuth2 to allow users to authenticate via Discord,
you must have created an application in the [Discord's Developers Portal](https://discord.com/developers/applications).

1. From your application overview, click OAuth2 in the sidebar:

    ![Discord OAuth2](images/discord-oauth2.png 'Discord OAuth2')

2. Now, you must store in a safe place both
   your application's Client ID and Client Secret
   (you will need them in below steps).
   If you don't know your application's Client Secret,
   click the `Reset Secret` button, so Discord generates
   a new Client Secret for you.

    ![Discord OAuth2 - Credentials](images/discord-oauth2-credentials.png 'Discord OAuth2 - Credentials')

3. To allow your application's end users to authenticate via Discord,
   you will need to add at least one redirect URI in the OAuth2 section
   of your application.

   For adding it, just click the `Add Redirect` button and type in
   your desired redirect URI:

   ![Discord OAuth2 - Redirects](images/discord-oauth2-redirects.png 'Discord OAuth2 - Redirects')

   ![Discord OAuth2 - Add Redirect URI](images/discord-oauth2-add-redirect-uri.png 'Discord OAuth2 - Add Redirect URI')