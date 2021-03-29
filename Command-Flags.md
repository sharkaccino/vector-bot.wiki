# `DM_ONLY`
This command can **only** be used in Direct Messages.

# `BOT_CHANNEL_ONLY`
If not in a DM, this command can **only** be used in designated bot channels/categories. (See `.channels.bot` in the config)

# `STAFF_CHANNEL_ONLY`
If not in a DM, this command can **only** be used in designated staff channels/categories. (See `.channels.staff` in the config)

# `STRICT`
Normally, users with the `bypassChannels` permission are exempt from the `BOT_CHANNEL_ONLY` flag. Additionally, users with the wildcard (*) permission are exempt from the `STAFF_CHANNEL_ONLY` flag.

This flag makes it so both restrictions are applied, regardless of permissions.

# `DELETE_ON_MISUSE`
Deletes the users message if any restriction results in the command not firing. Useful for reducing spam, or for commands that require particularly sensitive information as arguments.

# `HIDDEN`
Prevents this command from showing in the command list, unless the user has the `bypassHidden` permission.

If this command also has the `PERMS_REQUIRED` flag, the bot will treat this command as non-existent when any user attempts to use it without the required permissions.

# `NO_LOGGING`
Usage of this command will not be logged.

# `NO_LOGGING_ARGS`
Usage of this command will be logged, but arguments will be hidden.

# `LITE`
Allows this command to be loaded during modes 1 and 2

# `PERMS_REQUIRED`
Requires the user to have a permission group (inherited or otherwise) that allows usage of this command. **If this flag is omitted, this command will be public.**

# `NO_TYPER`
Ensures the bot will not start typing in the channel when this command is issued.