# MePhIT commands
- [Help](#Help)
- [Message manipulation](#message-manipulation)
- [Server organization](#server-organization)
- [Server setup](#server-setup)
- [Class organization](#class-organization)
- [MyTest commands](#mytest-commands)

## Help
### `help` - Get help on what commands are available.
**Syntax:** `help` [cmd]

**Arguments:**

`cmd` - command to get help on

**Description:**
Gives a brief help on what commands are available. If you need to get more detail on specific command, then you have to type `help cmd`, where `cmd` is the command at question. You can even apply `help` to `help` itself.

[Back](#mephit-commands)
***

## Message manipulation
### `rm` - remove the `num` last messages from the `@member` at `#channel`

**Syntax:** `rm [num] [@member] [#channel]`

**Arguments:**

`num` - amount of messages to delete from channel #channel. Default amount is 2.

`@member` - server member mention. If not specified, then messages will be deleted indiscriminately.

`#channel` - channel where to delete the messages

**Description:**
Removes the `num` last messages from the `@member` at `#channel`. All arguments are optional. If none of the arguments are provided, then equivalent command becomes `rm 2`. If no `#channel` is specified, then messages will be deleted on the current active channel. If no `@member` is specified, then `rm` will delete the `num` last messages of any user. Otherwise it'll delete `num` last messages of the `@member`.

***
### `clear` - Delete all messages on an active channel
**Syntax:** `clear`

**Arguments:** None

**Description:**
Deletes all the messages on the current active channel leaving it completely empty.

***

### `say` - post `text` at the given `#channel`
**Syntax:** `say [channel] [text]`

**Arguments:**

`channel` - channel to post a message

`text` - text to post in a message. Can consist of words, symbols, emojis in every possible combination

**Description:**
Posts a message of variable length at the given `#channel`. If `#channel` is not specified, then `say` posts a message at the current active channel.

***

### `info` - post informational message at the `#channel`.
**Syntax:** `info [channel] [text]`

**Arguments:**

`channel` - channel to post a message

`text` - text to post in a message. Can consist of words, symbols, emojis in every possible combination

**Description:**
Acts in the same way as a `say` command, but the message is prependent with the ℹ️ emoji

***

### `warn` - post important message at the `#channel`
**Syntax:** `warn [channel] [text]`

**Arguments:**

`channel` - channel to post a message

`text` - text to post in a message. Can consist of words, symbols, emojis in every possible combination

**Description:**
Acts in the same way as a `say` command, but the message is prependent with the ⚠️ emoji

***

### `crit` - post critical message at the `#channel`
**Syntax:** `crit [channel] [text]`

**Arguments:**

`channel` - channel to post a message

`text` - text to post in a message. Can consist of words, symbols, emojis in every possible combination

**Description:**
Acts in the same way as a `say` command, but the message is prependent with the ❗️ emoji

[Back](#mephit-commands)

***

## Server organization
### `setup all` - organize server
**Syntax:** `setup all`

**Arguments:** None

**Description:**

- Creates uncategorized channels `#rules`, `#info`
- Creates category `Class` with text channels `#chat`, `#submit-your-work-here` and voice channel `Common`
- Creates category `Bot controls` with a private text channel `#commands`
- Creates role for students `@student`, `@group-leader`
- Creates role for teacher `@teacher`
- Forbids role `@everyone` to change nickname on the server. It's done to prevent students to get random names and keep their names in accordance to the  group list

### `setup channels` - create server channels
**Syntax:** `setup channels`

**Arguments:** None

**Description:**

- Creates uncategorized channels `#rules`, `#info`
- Creates category `Class` with text channels `#chat`, `#submit-your-work-here` and voice channel `Common`
- Creates category `Bot controls` with a private text channel `#commands`

### `setup roles` - create server roles
**Syntax:** `setup roles`

**Arguments:** None

**Description:**

- Creates role for students `@student`, `@group-leader`
- Creates role for teacher `@teacher`
- Forbids role `@everyone` to change nickname on the server. It's done to prevent students to get random names and keep their names in accordance to the  group list

[Back](#mephit-commands)

***

## Server setup
### `set lang` - set server-specific language setting
**Syntax:** `set lang [language_string]`

**Arguments:**
`language_string` - language string. As of now available strings are: `ru`, `en`.

**Description:**
Set server-specific language setting.

### `set timezone` - set server-specific timezone
**Syntax:** `set timezone [timezone_name]`

**Arguments:**
`timezone_name` - Timezone display name. *Optional* argument

**Description:**
Set server-specific timezone setting. To get all available timezones execute the command without arguments.

[Back](#mephit-commands)

***

## Class organization
### `class start` - start a class
**Syntax:** `class start [class_duration] [time_before_the_break] [break_duration] [notify_before_class_end]`

**Arguments:** 
`class_duration` - Class duration in minutes. Default is 150.

`time_before_the_break` - Time before the *break start* event in minutes. Default is 60.

`break_duration` - Time between *break start* and *break over* events in minutes. Default is 15.

`notify_before_class_end` - Amount of time before the *class end* event in minutes. Default is 5.

**Description:**
Issues bot to make a class events schedule out of *class start*, *break start*, *break over*, *notify about the ending class*, *class end* and start the class timer. The bot will send the messages corresponding to each event type. The minimum amount of time known to class timer is a minute. Every time durations and spans are in minutes.

***

### `class stop` - stop the class
**Syntax:** `class start`

**Arguments:** None

**Description:**
Stop the class before the schedule. Triggers *class end* event.

***

### `class break` - schedule a break
**Syntax:** `class break`

**Arguments:** None

**Description:**
Schedules a break in the next minute and forces to reschedule the events between the previously unscheduled *break start*, *break over* events and *class over* event. If there's enought of time, then another break(s) can occur before the class ends.

***

### `class list` - form a student's list
**Syntax:** `class list [channel]`

**Arguments:**

`channel` - Text #channel where the student's list will be sent

**Description:**
Forms a student's list out of the `@student` role server members. If such member is either offline or invisible, then bot treats him/her as being absent. Otherwise bot treats student as beign present.

[Back](#mephit-commands)

***

## MyTest commands
### `mt start` - start the test
**Syntax:** `mt start [channel]`

**Arguments:**

`channel` - text #channel where to send information messages. If not specified, then the messages will be sent on the current active channel

**Description:**
Creates the temporary student's channels under the `---> TEST GOES HERE <----` category. Each channel is a private one and accessible only by specific student. Teacher has an access to all of the channels.

***

### `mt stop` - stop the test
**Syntax:** 

**Arguments:** None

**Description:**
Stops the test. Student answers won't be processed.

***

### `mt list` - get a list of available test files
**Syntax:** `mt list`

**Arguments:** None

**Description:**
Gets a list of the compiled MyTest test files in the MyTest folder. Returns relative filepaths to consume by `mt file` command.

***

### `mt file` - set MyTest file for a test
**Syntax:** `mt file [filepath-to-mytest-file]`

**Arguments:** `filepath-to-mytest-file` - relative path to the MyTest compiled file

`filepath-to-mytest-file` - relative path to the compiled MyTest file

**Description:**
Set the specified MyTest file for the next test to conduct. Will fail if no language set on the server.
Relative filepath for the `filepath-to-mytest-file` argument can be taken from the result of `mytest list` command.

***

### `mt clear` - remove temporary test channels
**Syntax:** `mt clear`

**Arguments:** None

**Description:**
Delete temporary test channels and their category. 

**Note:** bot will delete only the last created temporary test channels. So if you have other temporary test channels left you'll have to manually delete them.

[Back](#mephit-commands)

***
