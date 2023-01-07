# TowerOfDaedalus_WebApp_DiscordBot

<table>
<tbody>
<tr>
<td><a href="#commandmodule">CommandModule</a></td>
<td><a href="#commandhandler">commandHandler</a></td>
</tr>
<tr>
<td><a href="#discordbot">DiscordBot</a></td>
<td><a href="#discordbotoptions">DiscordBotOptions</a></td>
</tr>
<tr>
<td><a href="#resources">Resources</a></td>
<td><a href="#strings">Strings</a></td>
</tr>
</tbody>
</table>


## CommandModule

module class that stores all commands and phrases the bot should respond to

### cancelEventAsync

dummy command used only for testing TODO: remove prior to a release build

#### Returns




## commandHandler

class that specified how commands should be recieved and handled by the bot

### Constructor(client, commands, logger)

Retrieve client and CommandService instance via actor

| Name | Description |
| ---- | ----------- |
| client | *Discord.WebSocket.DiscordSocketClient*<br>the discord client |
| commands | *Discord.Commands.CommandService*<br>the command service |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedalus_WebApp_DiscordBot.DiscordBot}*<br>the logger to be used for logging messages |

### handleCommandAsync(messageParam)

Recieves a command and interprets it

| Name | Description |
| ---- | ----------- |
| messageParam | *Discord.WebSocket.SocketMessage*<br>message recieved form the server |

#### Returns

returns task complete

### installCommandsAsync

Identifies and loads the known commands

#### Returns

returns task complete


## DiscordBot

Primary base class of a discord bot used to respond to commands and send messages in Discord

### _client
options.botToken = Environment.GetEnvironmentVariable("DISCORD_BOT_TOKEN"); options.targetPublicChannel = Resources.targetPublicChannel; options.targetGMChannel = Resources.targetGMChannel; options.targetServer = Resources.targetGuildID; *
### Constructor(logger, optionsAccessor)

default constructor

| Name | Description |
| ---- | ----------- |
| logger | *Microsoft.Extensions.Logging.ILogger{TowerOfDaedalus_WebApp_DiscordBot.DiscordBot}*<br>the logger used to send messages |
| optionsAccessor | *Microsoft.Extensions.Options.IOptions{TowerOfDaedalus_WebApp_DiscordBot.DiscordBotOptions}*<br>the options accessor to set the bot options |

### allGuilds

A list of all guilds the bot has joined

### botReady

Event handler for when the bot has finished loading and is ready to run

#### Returns



### ExecuteAsync(stoppingToken)

method called when the service starts. logs a message and then starts the bot

| Name | Description |
| ---- | ----------- |
| stoppingToken | *System.Threading.CancellationToken*<br>token to indicate that the bot should stop |

#### Returns

task completion status

### joinedGuild(newGuild)

Event handler for when the bot joins a guild

| Name | Description |
| ---- | ----------- |
| newGuild | *Discord.WebSocket.SocketGuild*<br>the guid the bot just joined |

#### Returns

task complete

### leftGuild(leavingGuild)

Event handler for when the bot leaves a guild

| Name | Description |
| ---- | ----------- |
| leavingGuild | *Discord.WebSocket.SocketGuild*<br>the guild the bot left |

#### Returns

task complete

### Log(msg)

When a message is recieved this sends the appropriate message to the log

| Name | Description |
| ---- | ----------- |
| msg | *Discord.LogMessage*<br>Message to be sent to the log |

#### Returns

completed task state

### Options

field to store the configuration options for the bot

### statusChange(message)

Changes the bot's status message

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>the new status message to be set |

#### Returns



### statusMessage

Status message the bot displays on the server


## DiscordBotOptions

options class for the discord bot

### botToken

the authentication token for the bot

### targetGMChannel

the ID of the channel the bot should send messages in when the messages are meant for game masters

### targetPublicChannel

the ID of the primary channel the bot should operate in

### targetServer

the ID of the server the bot should operate in


## Resources

A strongly-typed resource class, for looking up localized strings, etc.

### Culture

Overrides the current thread's CurrentUICulture property for all resource lookups using this strongly typed resource class.

### ResourceManager

Returns the cached ResourceManager instance used by this class.

### targetGMChannel

Looks up a localized string similar to 953545586852888626.

### targetGuildID

Looks up a localized string similar to 866469546109173792.

### targetPublicChannel

Looks up a localized string similar to 953545490472009768.


## Strings

A strongly-typed resource class, for looking up localized strings, etc.

### audioFileNotFound

Looks up a localized string similar to File does not exist..

### audioNoPlaybackError

Looks up a localized string similar to Error: nothing is currently playing.

### botStatusSet

Looks up a localized string similar to The bot status has been changed.

### catAdminTrigger

Looks up a localized string similar to Admin Command triggered.

### catCmdTrigger

Looks up a localized string similar to Command triggered.

### catError

Looks up a localized string similar to Error.

### cmdCodesNull

Looks up a localized string similar to codes().

### cmdCodesUser

Looks up a localized string similar to codes(Username).

### cmdDowntimeStart

Looks up a localized string similar to startbotdowntime.

### cmdEvents

Looks up a localized string similar to events.

### cmdHelp

Looks up a localized string similar to help.

### cmdIAm

Looks up a localized string similar to iam.

### cmdMaint

Looks up a localized string similar to maint.

### cmdMyCode

Looks up a localized string similar to myCode.

### cmdMyCodes

Looks up a localized string similar to myCodes.

### cmdNewEvent

Looks up a localized string similar to newEvent.

### cmdPatchNotes

Looks up a localized string similar to patchNotes.

### cmdRSVP

Looks up a localized string similar to rsvp.

### cmdSetEventTarget

Looks up a localized string similar to setEventTarget.

### cmdSetMaint

Looks up a localized string similar to setmaint.

### cmdSetStatus

Looks up a localized string similar to setStatus.

### cmdSetTarget

Looks up a localized string similar to setTarget.

### cmdShowAllPatchNotes

Looks up a localized string similar to showAllPatchNotes.

### cmdShowEvent

Looks up a localized string similar to showEvent.

### cmdWhoAmI

Looks up a localized string similar to whoami.

### cmdWhoIs

Looks up a localized string similar to whois.

### codePlatformError

Looks up a localized string similar to Error: no platform found with that name. It is either misspelt or unsupported.

### codeSuccess

Looks up a localized string similar to Code successfully added.

### Culture

Overrides the current thread's CurrentUICulture property for all resource lookups using this strongly typed resource class.

### errorCmdDataMissing

Looks up a localized string similar to Notice: Command Data was not found. A new command data file will be created.

### errorEventExists

Looks up a localized string similar to Error: An active event with that name already exists, choose a different name, delete the exisiting event, or wait for the existing event to pass.

### errorEventNotFound

Looks up a localized string similar to No event found.

### errorEventTrigger

Looks up a localized string similar to Error: event trigger failed.

### errorMissingChar

Looks up a localized string similar to Error: No Character Found.

### errorTokenMissing

Looks up a localized string similar to error no token file found.

### eventAnnounceSet

Looks up a localized string similar to This channel will now recieve event announcments..

### exceptionEventTrigger

Looks up a localized string similar to Exception thrown--event trigger.

### exceptionNoCmd

Looks up a localized string similar to Exception thrown--invalidOperationException--No command found.

### helpFooter

Looks up a localized string similar to Legend: <required> [optional].

### logAppStart

Looks up a localized string similar to Application Start.

### logAudioDownload

Looks up a localized string similar to Begin video download.

### logAudioPlayback

Looks up a localized string similar to begin video playback.

### logBotReady

Looks up a localized string similar to Bot Ready.

### logErrorEventExists

Looks up a localized string similar to Event already exists.

### logRefreshSkip

Looks up a localized string similar to News refresh skipped due to lodestone maintenance.

### maintAddSuccess

Looks up a localized string similar to Maitenance has successfully been added.

### msgCharDisplay

Looks up a localized string similar to Displaying Character.

### msgCharSave

Looks up a localized string similar to Saving Character.

### msgDisplayAllEvents

Looks up a localized string similar to Displaying All Events.

### msgEventCreated

Looks up a localized string similar to Event Created.

### msgEventNotFound

Looks up a localized string similar to Error: no event found with that name.

### msgFieldNotFound

Looks up a localized string similar to Error: No field found with that name.

### msgHelp

Looks up a localized string similar to Displaying Help.

### msgHelpSpecific

Looks up a localized string similar to Displaying Help on a specific command.

### msgNoCurrentMaint

Looks up a localized string similar to There is no upcoming maintenence currently.

### msgPatchNotes

Looks up a localized string similar to Displaying Patch Notes.

### msgRepeat

Looks up a localized string similar to Advanced date based on repeat.

### msgShowEvent

Looks up a localized string similar to Displaying Event.

### msgUnkownError

Looks up a localized string similar to Error: An unknown error has occured.

### noVoiceChannelError

Looks up a localized string similar to User must be in a voice channel, or a voice channel must be passed as an argument..

### ResourceManager

Returns the cached ResourceManager instance used by this class.

### utilityAnnounceSet

Looks up a localized string similar to This channel will now recieve utility announcments..
