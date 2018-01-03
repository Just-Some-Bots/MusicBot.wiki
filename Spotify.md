> ⚠️ This feature is currently in development and is only available in the `review` branch of the bot. It will likely be released in version 1.9.7. If you attempt to use it, be aware that it may be buggy or break.

MusicBot has limited integration with Spotify, in that it automatically converts playlist links, song links, and Spotify URIs to their nearest match equivalents on YouTube. Full integration isn't possible because Spotify does not allow you to stream or download full tracks, but this is a reasonable alternative.

To enable Spotify integration, you need to do a few things, including obtaining an access code that we will use on calls to Spotify's API.

## Setting up
### Create an application
1. First, you need to create a Spotify application. Go to https://beta.developer.spotify.com/dashboard/applications and you will be prompted to login to a Spotify account. Log in, and then you'll reach the applications page.
2. Click the **Create an app** button at the top right, and then choose **No** when asked if you're developing a commercial integration.
3. Name your application whatever you like, e.g MusicBot, and give it a short description. Then tick all three boxes, and click **Create**.

### Configure MusicBot
1. Open your `options.ini` [configuration file](https://github.com/Just-Some-Bots/MusicBot/wiki/Configuration), and fill in the options `Spotify-ClientID` and `Spotify-ClientSecret` with the details on your Spotify application page. You can find them on the left side of your application's page (press '**Show client secret** to show your client secret)
2. [Re]start the bot. If your details are valid, you will be able to use the bot's Spotify integration. If not, it will be disabled and you will be informed in the console with a warning (the bot will still continue to start).

## Using it
After configuring the bot with valid Spotify application credentials, you will be able to use Spotify URIs with the `play` command for **tracks**, **albums**, and **user playlists**.

When queueing albums or playlists, your permissions for playlists in the permissions file **still apply**, along with the length of songs. **To obtain a Spotify URI**, right-click any media in Spotify, go down to **Share** on the context menu, and then **Copy Spotify URI**. The URI will look something like `spotify:track:5SE57ljOIUJ1ybL9U6CuBH`.

![Screenshot](https://i.imgur.com/mit6I2f.png)