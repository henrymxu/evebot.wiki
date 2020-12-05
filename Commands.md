# Commands Architecture

E.V.E Bot registers commands on initial runtime.  Once a command is declared, there is no need to explicitly register them anywhere.
This Wiki Page details the process of how a command is registered, parsed, and dispatched.  It also details how a developer should go about implementing a new command.

## Commands
Commands are implemented by extending the base [Command](https://github.com/henrymxu/evebot/blob/main/src/commands/Command.ts) class.  Examples of commands can be found in the various folders inside the [commands](https://github.com/henrymxu/evebot/blob/main/src/commands/Command.ts) package.

Commands that require bot voice or user voice should extend the [VoiceCommand](#VoiceCommands) class instead for handling of `VoiceConnection` situations.

The following are a list of features that are automatically done for you by the command architecture on runtime:
* Registration of the command on startup (so long as the path that the new Command class lies in the current registry path)
* Execution of the command with `context`, argument values, executing user, and message source (e.g text message)
* Description of command details using the `help` command.  This includes command description, arguments, argument descriptions, examples, etc.
* Validation of executing users `permissions` and `privileges` (see [Privileges]() for details) 
* Throttling (optional) of the command if user has executed too many times within a set time span
* Validation of argument values through the `validate` function field optional for any argument
* Validation that arguments labelled as required are available
* Execution of the optionally implemented `preExecute` method (along with the optionally implemented preExecuteFailed` method if the promise is rejected)
* Ability to be aliased through the `alias` command

#### Command TL;DR
Creating a new command requires extending the [Command](https://github.com/henrymxu/evebot/blob/main/src/commands/Command.ts) class.  Once the command has been implemented, it should ideally be able to function without having to modify any other code.  When a developer is implementing a command, they should only have to deal with implementing the feature of the command (e.g playing music, clipping a user), and not dealing with help methods, validation of arguments, etc.

### VoiceCommands
[VoiceCommands](https://github.com/henrymxu/evebot/blob/main/src/voice/VoiceCommand.ts) are an extension of the Command class.  The VoiceCommand class simply implements a set of checks required during the `preExecute` stage.  A VoiceCommand can require that a certain state be fulfilled before the command is executed in order to prevent unnecessary or undesired joining/leaving/movement of the bot to/from/among VoiceChannels.

These states are implemented as abstract method that return a boolean:
* botMustBeInTheSameVoiceChannel
> The bot must be in the same voice channel as the user
* botMustAlreadyBeInVoiceChannel
> The bot must have already been in a voice channel
* userMustBeInVoiceChannel
> The user must be in a voice channel

Before the command is executed, all these checks will be done, if they all pass, the bot will then prepare to join / move to the correct voice channel in order to execute the command.

To determine if a bot will join a channel to execute a command, it will check the following protected method:
* botShouldNotJoinVoiceChannelIfNotReady
> Returns false by default (i.e will join channel) 

Thus, if the command requests that the bot not join the correct voice channel if it was not already, the executed command will reject the promise during the `preExecute` stage.  If the bot requests that the bot do join the voice channel, the executed command will be executed after the join voice channel promise is resolved.

#### VoiceCommand TL;DR
Developers can indicate whether or not they want to have the bot joining the channel or moving from channel to channel based on the executing command.  They can also indicate whether or not users who are not in a voice channel are allowed to execute the command

## Registry

#### Registry TL;DR
The registry registers all the commands during runtime on startup.  It holds a reference to all command keywords and their matching commands.  It also resolves aliased command keywords to their hardcoded keyword.  

## Dispatcher

#### Dispatcher TL;DR
The dispatcher handles everything from when a user wishes to start a command (e.g sending a message), to parsing the message for the keyword and arguments, checking permissions / privileges of the user, running the pre execution of the command, and finally executing the command.

## Parser

#### Parser TL;DR
The parser handles the parsing and validation of the command message.