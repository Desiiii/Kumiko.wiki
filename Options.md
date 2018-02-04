# Kumiko's Options.
Kumiko has a list of options that you can use to help you out a little bit in guild management.

Option | Usage | Description
--- | --- | --- 
disable | `kumiko disable <channel>` | This allows you to disable a text channel from commands being used.
enable | `kumiko enable <channel>` | This allows you to re-enable a previously disabled text channel.
joinmessage | `kumiko joinmessage <message>` | This allows you to set this guild's joinmessage using the [modifiers](https://github.com/Desiiii/Kumiko/wiki/Modifiers). This command requires there to be a welcome channel set.
leavemessage | `kumiko leavemessage <message>` | This allows you to set the leavemessage for when a user leaves the guild using the [modifers](https://github.com/Desiiii/Kumiko/wiki/Modifiers). This command requires there to be a welcome channel set.
logs | `kumiko logs <channel>` | This allows you to set a channel for server logging.
modlogs | `kumiko modlogs <channel>` | If this channel is set, a message will be sent here on moderation commands being successfully used.
muterole | `kumiko muterole <role>` | This allows you to set the mute role for the `kumiko mute` command.
votechannel | `kumiko votechannel <channel>` | Set a channel for voting, adding a ✅ and ❌ reaction on each message sent.
welcome | `kumiko welcome <channel>` | Set a channel for welcoming users; aka using the joinmessage and leavemessage options.

There are also some test commands to allow you to see if the options you set will work.

Test Command | Usage | Description
--- | --- | ---
check | `kumiko check` | Sends you a list of all of the set variables for this guild.
logtest | `kumiko logtest` | Attempts to send a message to the log channel. If it fails, it will tell you.
modifiers | `kumiko modifiers <message>` | Test a join/leave message using the modifiers.
modlogtest | `kumiko modlogtest` | Attempts to send an embedded message to the mod log channel. If it fails, it will tell you.