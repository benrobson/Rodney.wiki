#### 1. Main
- [x] 1.0 Create the Bot Framework.
- [x] 1.1 Create a basic command handler.
- [ ] 1.2 Split Commands and Guild Events into a separate folder.

#### 2. Guild Events (mostly in #audit-log)
- [ ] 2.1 Display notification when a user joins a guild.
- [ ] 2.2 Display notification when a user leaves a guild.
- [ ] 2.3 Display notification when a user has been warned.
- [ ] 2.4 Display notification when a user has been reported.
- [ ] 2.5 Display notification when a user has been kicked.
- [ ] 2.6 Display notification when a user has been banned.
- [ ] 2.7 Display notification when a user has been unbanned.
- [x] 2.8 Display notification when a user has been temporarily muted.
- [x] 2.9 Display notification when a user has been unmuted.

#### 3. Commands
- [x] 3.1 Create a command to display information about the bot.
- [x] 3.2 Create a command to display information about a user.
- [x] 3.3 Create a command to display information about the development roadmap and a link to this page.
- [ ] 3.4 Create a command to change the prefix of the bot.

#### 4. Moderation
- [ ] 4.1 Create a Report Command.
 - *Needs to be tested on a public server*
- [ ] 4.2 Create a Warn Command.
- [ ] 4.3 Create a Kick Command.
 - *Needs to be tested on a public server*
- [ ] 4.4 Create a Ban Command.
 - *Needs to be tested on a public server*
- [ ] 4.5 Create an Unban Command.
- [ ] 4.6 Create a Purge Command to delete messages in a channel, in bulk.
- [x] 4.7 Create a Temporary Mute Command.
- [ ] 4.8 Send a direct message to the user when they have been warned.
- [ ] 4.9 Send a direct message to the user when they have been kicked.
- [ ] 4.10 Send a direct message to the user when they have been banned.
- [ ] 4.11 Send a direct message to the user when they have been temporarily muted.

#### 5. Console Logging
- [ ] 5.1 Log from console when a user joins a guild.
- [ ] 5.2 Log from console when a user leaves a guild.
- [ ] 5.3 Log from console when a user has been warned.
- [ ] 5.4 Log from console when a user has been reported.
- [ ] 5.5 Log from console when a user has been kicked.
- [ ] 5.6 Log from console when a user has been banned.
- [ ] 5.7 Log from console when a user has been unbanned.
- [ ] 5.8 Modify and make a professional and cleaner ready event.

#### 6. Future Features
- [ ] 6.1 Introduce a database.
- [ ] 6.2 Create a Web Interface for Bot Administrator.
- [ ] 6.3 Automate the process to create a #audit-log channel if the guild doesn't already have one.
- [ ] 6.4 Create a module to allow users to play or stream music via the bot.
- [ ] 6.5 Log via the console errors and warnings having to do with the Bot to alert the Bot Administrator.
- [ ] 6.6 Create rotating setActivity messages to change and appear every X amount of minutes.
  - Operating on X servers for X users.
- [ ] 6.7 setActivity changes to LIVE when a streamer goes live, it will make a link to a stream that is live.
- [ ] 6.8 If a new version of the bot is ready to use and the user is `OUT OF DATE` it will alert them on startup via console and a message in the #audit-log channel.
- [ ] 6.9 Implement a swear filter.
- [ ] 6.10 Implement a Discord Invite detector, whenever a Discord invite is sent, the bot will:
 - Delete the message
 - Warn the user for advertising

#### 7. Issues
- [ ] 7.1 Allow embeds to work in `return` to beautify error messages.