# Introduction
One of the new things that have been added in Beta Version 1 of the bot is the `warn` command.
Every time when the warn command is used, the user will get a `point` stored in the .json file `warnings.json`.
If the user is warned enough times, the bot will Automatically Punish them.

You can check a users Warning level by using the command `warnlevel @username`.

## Just a small note...
At this point in time bot administrators cannot control what the punishments are, it is the default and hardcoded into the bot itself, at this point in time. Probably in future releases we will allow it to be changed.

In the meantime you can stick with the normal setup by me using the default Automatic Punishment System or you can just use the normal commands manually `kick, ban, tempmute`.

### Automatic Punishment System
This is how the Automatic Punishment System will work at this present time:

Number of Warnings | Punishment
------------- | -------------
2 | User will be Muted for 5 minutes
3 | User will be Muted for 15 minutes
4 | User will be Muted for 1 hour
5 | User will be kicked from the guild/server
6 | User will be Muted for 1 day