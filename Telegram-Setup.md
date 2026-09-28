_These steps are for IRLP.RefConnMon 2.0 and later. In 1.x the settings file was named `IRLP.RefConnMon.exe.config`; the Telegram settings themselves are the same._

In order to send yourself a message via Telegram you need to do 3 things: create a bot, get your chat id, and start a chat with that bot. Then you put the bot's token and your chat id in the settings file.

## Step 1: Set up your bot
All Telegram bots have global visibility. This is important when setting the name for your bot. I have several bots, so I name them myusername_botname. This makes it so my bots all have similar names.

In order to set up a bot, you need to start a chat with [@BotFather](https://t.me/BotFather). Send the message `/newbot` and the BotFather will walk you through setting up your new bot. This is what a typical conversation will look like:

```
Russell:    /newbot
BotFather:  Alright, a new bot. How are we going to call it? Please choose a name for your bot.
Russell:    test_123456
BotFather:  Good. Now let's choose a username for your bot. It must end in `bot`. Like this, for example: TetrisBot or tetris_bot.
Russell:    test_123456_bot
BotFather:  Done! Congratulations on your new bot. You will find it at t.me/test_123456_bot. ...

            Use this token to access the HTTP API:
            123456789:AAExample-Token-Replace-With-Yours
```

Congratulations, you have created a bot! Save the access token (the long value with a `:` in the middle). You will need it in Step 4. Treat it like a password: anyone who has it can send messages as your bot. If it ever leaks, send `/revoke` to @BotFather to get a new one.

## Step 2: Get your chat id
Start a chat with [@idbot](https://t.me/idbot) and send the message `/getid`. The chat id will be a number like `394882049`.

If that bot doesn't answer, you can get the id from Telegram directly: do Step 3 first, send your bot any message, then open this address in a browser (put your token in place of `<TOKEN>`):

```
https://api.telegram.org/bot<TOKEN>/getUpdates
```

Look for `"chat":{"id":394882049` in the result; that number is your chat id.

To get the messages in a **group** instead, add your bot to the group, send a message in the group, and use the `getUpdates` address above. Group chat ids are negative numbers (for example `-1001234567890`); include the minus sign.

## Step 3: Start a chat with your new bot
This is easy. Just open a new chat with @your_bot_name and press **Start**. This is necessary, though, or your bot will be unable to send messages to you (the program will log a "chat not found" error).

## Step 4: Put your token and chat id in the settings
Open `IRLP.RefConnMon.dll.config` (next to the program), fill in your values, and turn on the Telegram messages you want:

```xml
<add key="TelegramError" value="Y"/>
<add key="TelegramStatus" value="Y"/>

<add key="BotToken" value="123456789:AAExample-Token-Replace-With-Yours"/>
<add key="DestinationID" value="394882049"/>
```

- `TelegramStatus` = `Y` sends a message when a station connects to or disconnects from one of your reflectors.
- `TelegramError` = `Y` sends a message when the program hits an error.

### Optional: keep the token out of the settings file
Instead of putting the token in the file, you can set it as an environment variable. It wins over the value in the file:

- Windows (Command Prompt, saved for your user): `setx IRLP_REFCONNMON_BOTTOKEN "123456789:AAExample-Token-Replace-With-Yours"`
- Linux (cron line): `*/2 * * * * cd /path/to/IRLP.RefConnMon && IRLP_REFCONNMON_BOTTOKEN='123456789:...' ./IRLP.RefConnMon`

The same works for the chat id with `IRLP_REFCONNMON_DESTINATIONID`.

## Step 5: Test it
Run the program once. If a station connects or disconnects you'll get a message. If nothing arrives, check `ErrorLog.txt` next to the program:

- **Bot token invalid**: the `BotToken` value is wrong or incomplete; copy it again from @BotFather.
- **Unauthorized**: the token was revoked or mistyped.
- **Bad Request: chat not found**: the `DestinationID` is wrong, or you haven't pressed Start in the chat with your bot (Step 3).