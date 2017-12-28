<p align="center">
<img src="http://i.imgur.com/iVHLcAU.png">
</p>

### I'm getting a "Failed environment check: bot was not installed using Git" error
This error indicates that you did not use `git clone` to install the bot, and instead downloaded it as a ZIP file. We no longer support users who download the ZIP file for the bot as it can cause too many issues. For the correct installation steps, see https://github.com/Just-Some-Bots/MusicBot/wiki. Any video tutorials and guides on YouTube are not official and may be outdated.

### I'm receiving a websocket issue when I update my dependencies, help!
If you are getting an error in red text when you update your dependencies and it says something about websockets, this may be due to conflicting versions of python installed on your system. We recommend removing all version of python that you don't need and installing just just one version of python. Remember Python version 3.5.1+ is required for this bot.

### How do I create a bot account?
1. Go to the [Discord developers](https://discordapp.com/developers/applications/me) page
2. Click **New Application**
3. Give your bot a **name** and an **icon**, then press **Create Application** (leave other fields blank)
4. On the next page, click **Create a Bot User**
5. Next to **Token**, click **Click to reveal** to see your token
6. Enter your token inside the **configuration file** for the bot. Need help? [See here](https://github.com/Just-Some-Bots/MusicBot/wiki/Configuration#credentials)

<p align="center">
<img src="http://i.imgur.com/cN4YehO.png">
</p>

### How do I add my bot account to a server?
> **Note**: You can only add a bot account to a server that you have **Manage Server** permissions on.

The link to add your bot account to a server is **provided in the console window** when you **run the bot and it is not on any servers**.

**To get this link manually**, go to the [Discord developers](https://discordapp.com/developers/applications/me) page and click on your **application**. At the top, you will find the bot account's `Client ID`.

    https://discordapp.com/oauth2/authorize?&client_id=<CLIENT ID>&scope=bot&permissions=0

Replace `<CLIENT ID>` in the link above with the Client ID from your application page, and then go to the URL on a browser. There, you'll be able to add it to servers.

### How do I get an ID?
**To get IDs**, turn on Developer Mode in the Discord client (`User Settings` -> `Appearance`) and then right-click your name/icon **anywhere** in the client and select `Copy ID`.

**For role IDs**, you instead need to start the bot and use the command `!listids`. Role IDs aren't obtainable using Developer Mode.

<p align="center">
<img src="http://i.imgur.com/GhKpBMQ.gif">
</p>

### What sites can the bot play music from?
The bot uses **youtube-dl**. View [list of supported sites](https://rg3.github.io/youtube-dl/supportedsites.html).

### How do I play a YouTube playlist?
To play a YouTube playlist with the bot, ensure you use the correct URL for the playlist. Example:

- :no_entry_sign: `https://www.youtube.com/watch?v=DksSPZTZES0&list=PLpuDUpB0osJmZQ0a3n6imXirSu0QAZIqF&index=1`
- :white_check_mark: `https://www.youtube.com/playlist?list=PLpuDUpB0osJmZQ0a3n6imXirSu0QAZIqF`

### Does the bot support Spotify, Deezer, etc?
**No**. This is mostly because it violates the Terms of Service agreements of those services.

### Does the bot support Twitch and other streams?
**Yes**, using the `!stream` command. Bare in mind that this is an experimental feature and not always guaranteed to work as intended.

### Can the bot play music that's already on my computer?
**No**, but it will very soon.

### Can I modify the bot?
**Yes**, [read here](https://github.com/Just-Some-Bots/MusicBot/wiki/Modification/).

### Can I play a YouTube "Mix"?
**No**. Only user playlists are supported by the bot, YouTube's generated playlists do not count as this.

### What license does the bot use?
The bot is licensed under the **MIT License**.

### (MacOS) `Warning:ffmpeg-3.x.x already installed, it's just not linked`?

To resolve this issue of FFMPEG not linking itself run the following command:

    brew link ffmpeg

If you still get the error that it isn't linked try the following. First remove ffmpeg from your system:

    brew uninstall ffmpeg

Now update all your brew packages and references.

    brew update
    brew upgrade --all
    brew cleanup

Now install ffmpeg on your system, and link it up:

    brew install ffmpeg --force
    brew link ffmpeg

Now you should be good to go.

### (MacOS) Brew link isn't working!?

    Error: The `brew link` step did not complete successfully
    The formula built, but is not symlinked into /usr/local
    Could not symlink bin/a2x
    /usr/local/bin is not writable.

If you get the above error when trying to link FFMPEG run the following command then try linking again:

    sudo chown -R `whoami`:admin /usr/local/bin
