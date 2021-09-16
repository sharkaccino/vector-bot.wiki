# Guidelines
Here you'll find some very basic rules that, if followed, will make development on this bot a lot more streamlined for everyone involved.

1. Comment your code like your life depends on it.
   - If you think your future self might not be able to read it, it needs to be commented.
   - If you used a clever one-liner, explain the process in a comment.
   - If you used some obscure variable name, explain what it means in a comment.
   - If your logic is convoluted, explain each step in a comment.
2. DO NOT push massive amounts of work in a single commit. Work on bits a pieces at a time, and commit them separately.
   - This helps with keeping track of what things were added or changed, as well as helping to find bugs if they appear.
3. Make sure your commit messages are clear and concise. This also extends to the commit descriptions, if you use those.
   - ✅ **DO:** `jarfix: updated the link` 
   - ❌ **DON'T** `someBODY once TOLD ME`
   - ✅ **DO:** `owo: fixed guild setting synchronization`
   - ❌ **DON'T:** `fixed that fucking owo bug`

# Prerequisites
- [Node.js 16.9.0 or later.](https://nodejs.org/en/)
- All file extensions enabled in your file browser of choice.
- Your own Discord server and bot token for testing.

# Environment Set Up
1. Make a fork of this repository, and then clone that fork to whatever device you're planning to work on.

2. Open a terminal/command prompt and navigate to your folder with the cloned files.

3. Run the command `npm install`.

4. Navigate to the `/cfg/` folder.

5. Copy of all the `.TEMPLATE` files and rename them to remove their `.TEMPLATE` extensions.
   - **Make sure you modify these files before trying to start the bot for the first time!** See: [Bot Configuration Files](bot-configuration-files)