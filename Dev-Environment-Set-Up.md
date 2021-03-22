# Discord Server Set up

You will need your own server to test your fork of the bot. In your server, you will need **at least** 2 text channels:

1. A regular channel to issue bot commands in.
2. A "cache" channel for the bot to upload files to.

This is the **absolute** bare minimum to get the bot running. You can create additional channels for logging if needed. See the config reference for details.

# Discord Bot Registration

### 1. Head to [Discord's Developer Portal](https://discord.com/developers/applications/) and create an application.
You can give it any name and icon you want, it's not important.

### 2. In the side panel on the left, click on the "Bot" tab and then click "Add Bot".
You can change the username if you want. Again, doesn't matter. Do note that the username in this panel is the one that will actually display to users in Discord.

### 4. Invite the bot to your Discord server.
[You may find this web tool immensely useful for this step.](https://discordapi.com/permissions.html)

### 3. You're done! ...Mostly.
Before closing the page, make sure you know how to get back here.

# Forking & Cloning

### 1. Make a fork of the repository.
For those with permission: Please DON'T push updates directly to the master branch. **Always use pull requests!!!**

### 2. Clone the forked repository to your own device.
I recommend using [GitHub Desktop](https://desktop.github.com/) since it's just *infinitely* easier. 
[Here's an official guide.](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/cloning-and-forking-repositories-from-github-desktop)

### 3. Open a command prompt or terminal and navigate to the folder containing the repository files.

### 4. Run the command `npm install` and wait for it to finish.
This could take a minute or two. This will install the additional dependencies Vector requires. Once finished, you can safely close the command prompt/terminal.

### 5. Navigate to the `./cfg` folder with your file browser.

### 6. Make a copy of the file `keys.json.EDITTHIS` and rename it to `keys.json`.

### 7. From the "Bot" tab of your Discord application, copy and paste your bot token into the `discord` property of `keys.json`.
It should look like this:
```json
{
    "discord": "YOUR_TOKEN_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

### 8. You're pretty much done. In the bot's main folder, run the command `npm start`, and it will automatically create the additional folders and files required to run before starting.
If you're on Windows, you can also just run `init.bat`.

---

If you have any problems getting the bot set up, feel free to join our Discord for help.
### https://discord.gg/s5nQBxFPp2