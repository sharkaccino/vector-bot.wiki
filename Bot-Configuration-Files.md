Vector has several configuration files that are used internally. Note that these may change fairly often with each update. If you see outdated information on this page, please let us know. Thanks!

# bot.json
This is Vector's main configuration file. Most of these properties will have default values filled in, but if you want the bot to start, you will need to make some changes.

### dev
Properties that are generally only used during development and debugging.

| Key | Value Type | Description
| :---: | :---: | :--- |
| `dev.discord_user_id` | `String` | Your own Discord user ID. |
| `dev.user_whitelist` | `String[]` | A list of user ID's for people you'd like to grant access to while the bot is in debug mode. |


### dev.exec
Configuration for Vector's /exec command.

| Key | Value Type | Description
| :---: | :---: | :--- |
| `dev.exec.verbose` | `Boolean` | Enable verbose output. |
| `dev.exec.inspect_depth` | `Integer` | A number specifiying the max depth to search through objects. |

### cache
Configuration for Vector's asset cache system. This is really only used to store custom icons.

| Key | Value Type | Description
| :---: | :---: | :--- |
| `cache.guild_id` | `String` | Cache Guild ID. |
| `cache.channel_id` | `String` | Cache Text Channel ID. |

### resetcheck
Vector has a system for automatically restarting in the event of a crash. These properties control how often Vector is allowed to recover from crashes, to avoid spamming Discord's API with login requests. Note that, as of writing, the maximum login count within a 24 hour period is 1000.

| Key | Value Type | Description
| :---: | :---: | :--- |
| `resetcheck.min_reset_warning` | `Integer` | The minimum restart count for warnings to be printed in the console and log files. Note that reset counts are erased every hour. |
| `resetcheck.max_resets_per_hour` | `Integer` | If the bot restarts more than this amount of times, it will immediately shut down. |

### api
While running, Vector has a web server subprocess that handles API requests, which is mainly used to interact with the bot's databases. This is used both locally and externally.

| Key | Value Type | Description
| :---: | :---: | :--- |
| `api.port` | `Integer` | The port to listen on. |

# bot_debug.json
While in Debug Mode, this file is used to overwrite top-level properties from `bot.json` using [Object.assign()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign). All properties are optional, and any that are left out will simply default to top-level properties as specified in `bot.json`.

To help visualize this, here's an example:

```javascript
// bot.json
{
  "number": 123,
  "bool": true,
  "obj1": {
    "cool_string": "the quick brown fox jumps over the lazy dog"
  },
  "obj2": {
    "important": 9999,
    "data": {
      "some": "thing"
    }
  }
}

// bot_debug.json
{
  "obj1": {
    "new_string": "i'm bored"
  },
  "obj2": {
    "data": {
      "function": "elseif",
      "whatever": "blah"
    }
  }
}

// result
{
  "number": 123,
  "bool": true,
  "obj1": {
    "new_string": "i'm bored"
  },
  "obj2": {
    "data": {
      "function": "elseif",
      "whatever": "blah"
    }
  }
}
```

# keys.json
This is the important one. This file will contain your bot's API tokens. **Make sure nobody but you can read this file.**

| Key | Value Type | Description
| :---: | :---: | :--- |
| `discord` | `String` | Your Discord bot token. (see: [Discord Bot Registration](discord-bot-registration)) |