# Prerequisites
- [Node.js 14.15.4 or later](https://nodejs.org/en/)
- All file extensions enabled in your file browser of choice.
- Your own Discord server and bot token for testing.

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

### 7. Copy and paste your bot token into the `discord` property of `keys.json`.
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