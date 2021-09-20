# `message`
[`Discord.Message`](https://discord.js.org/#/docs/main/stable/class/Message) The original input message.

# `args`
`String[]` Arguments for this command.

# `data`
`Object` Extra miscellaneous data.

# `data.member`
`Discord.GuildMember` The message author as a guild member. **This is only available when the command is marked as exclusive to a guild.**

# `data.perms`
[`Vector.Permissions`]() Permissions data for this user.  **NOT available in DMs, unless the command is marked as exclusive to a guild.**

# `data.input`
[`Vector.CommandInput`]() The full command input data.