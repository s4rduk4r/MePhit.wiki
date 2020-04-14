# MePhIT normal workflow
### [Русская версия](https://github.com/s4rduk4r/MePhit/wiki/MePhIT-%D1%88%D1%82%D0%B0%D1%82%D0%BD%D0%B0%D1%8F-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0)

## Before you start (If you're hosting the bot)
You'll need to create a `settings.json` file in bot root folder. The structure of the `settings.json` is below:

```json
{
  "token": "your-token-here",
  "command_prefix": "!",
  "proxy_settings": "",
  "emoji_success": ":white_check_mark:",
  "emoji_fail": ":x:",
  "emoji_answer": [
    ":zero:",
    ":one:",
    ":two:",
    ":three:",
    ":four:",
    ":five:",
    ":six:",
    ":seven:",
    ":eight:",
    ":nine:"
  ],
  "mytest_folder": "mytest/tests",
  "localization_folder": "localization",
  "localization": [
    "ru_RU",
    "en_US"
  ],
  "language": "ru_RU"
}
```
The value meanings are:
- *token* is a Discord bot token holder
- *command_prefix* is a character set that bot will interpret as a start of command
- *proxy_settings* is a http-proxy string
- *emoji_success* is a reaction emoji that bot will respond with to successfully executed command
- *emoji_fail* is a reaction emoji that bot will respond with to a failed command
- *emoji_answer* is a reaction emoji set for the test answers
- *mytest_folder* is a root folder for the compiled MyTest test files
- *localization_folder* is a folder with localization strings files
- *localization* enumeration of which localization strings should be loaded
- *language* is a default language set

## Setup bot
1. Make the bot join your server
2. After the bot has successfully joined your server set server language with `set lang <language>` command. For now the supported strings are 'ru', 'en'
3. Set server timezone with `set tz <timezone>` command. To get all available timezones use `set tz` command without any arguments.

## Server organization
3. Create channels and roles by executing `setup all` command
4. Invite students to your server and assign them `@students` role. Make group leader with `@group-leader` role. This role doesn't have any privileges to the `@students` but helps highlight group leader with a color.
5. Assign yourself `@teacher` role. This will give your account a color and will separate you from the students.

**Note:** MePhIT doesn't delete previously created channels and roles, so you'll have to manually delete them if necessary.

## Class organization
1. To start the class execute `class start #chat`. Bot will inform everyone on the #chat channel that the class has started.
2. Form the list of the present and absent students by executing `class list`
3. To make an unscheduled break execute `class break`. This will schedule a break to trigger on the next minute.
4. To finish the class early use `class stop`

## Testing students
1. Check what test files are available by `mt list`.
2. Copy the needed file from the bot response.
3. Paste file into `mt file <paste-your-mytest-file-here>`. In case of successful file load bot will respond with an info message.
4. Start the test with `mt start #chat`
5. Every server member will receive a notification about test being started in next 2 minutes. At the same time for each member with @student role will be created a temporary test channel under the **"Test goes here"** category. The questions will appear on the student's temporary test channels. Student's aren't able to look into another's channel. Teacher is able to look inside the student's channels. After the pre-test timeout is over the questions will appear, marked with bot reactions. In order to answer the question, student has to click on the reaction corresponding to the question answer. The tests are limited in time. During the test student is able to change his/her mind and reanswer as many times as he/she wishes. After the time is over bot goes through the reactions and collects the answers. At the end of the test the results post will appear on the students channels. Additionaly the test result summary on all students' results will appear on the #chat channel.
4.If you wish to abort the test, then use `mt stop`
5. After the test is over. Even if it's been aborted you have to clean the temporary test channels. Use `mt clear` command.
