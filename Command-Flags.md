# `DM_ONLY`
This command can **only** be used in Direct Messages.

# `STAFF_CHANNEL_ONLY`
If not in a DM, this command can **only** be used in designated staff channels/categories. (See `.channels.staff` in the config)

# `STRICT`
Normally, users with the `bypassChannels` permission are allowed to use commands outside of designated bot channels as listed in `.commands.bot_channel_only`. Additionally, users with wildcard (*) or Administrator permissions are exempt from the `STAFF_CHANNEL_ONLY` flag.

This flag makes it so both restrictions are applied, regardless of permissions.

# `DELETE_ON_MISUSE`
Deletes the users message if any restriction results in the command not firing. Useful for reducing spam, or for commands that require particularly sensitive information as arguments.

# `FORCE_HIDDEN`
Prevents this command from showing in the command list. While server managers can choose which commands are hidden to users, this forces a command to always be hidden regardless of the server's config or the user's permissions. Bot developers are exempt from this, of course.

# `NO_LOGGING`
Usage of this command will not be logged.

# `NO_LOGGING_ARGS`
Usage of this command will be logged, but arguments will be hidden.

# `LITE`
Allows this command to be loaded during mode 1.

# `DEVELOPER_ONLY`
This command can only be used by bot developers.

# `NO_TYPER`
Ensures the bot will not start typing in the channel when this command is issued.