Welcome to the IRLP.RefConnMon wiki!

**IRLP.RefConnMon** watches the [IRLP status page](http://status.irlp.net/index.php?PSTART=9) and sends you an email and/or Telegram message when a station connects to or disconnects from your favorite IRLP reflectors. Run it on a schedule (every 1-5 minutes) and you'll know who's on the reflector without watching it.

**Current version: 2.0**. [Release notes](https://github.com/Russell-KV4S/IRLP.RefConnMon/releases/latest)

## Download
Get the zip for your system from the [latest release](https://github.com/Russell-KV4S/IRLP.RefConnMon/releases/latest):

| System | Zip |
|---|---|
| Windows (Intel/AMD PC) | [IRLP.RefConnMon.zip](https://github.com/Russell-KV4S/IRLP.RefConnMon/releases/latest/download/IRLP.RefConnMon.zip) |
| Linux x64 (PC or server) | [IRLP.RefConnMon-linux-x64.zip](https://github.com/Russell-KV4S/IRLP.RefConnMon/releases/latest/download/IRLP.RefConnMon-linux-x64.zip) |
| Raspberry Pi, 32-bit OS (`uname -m` shows `armv7l`) | [IRLP.RefConnMon-linux-arm.zip](https://github.com/Russell-KV4S/IRLP.RefConnMon/releases/latest/download/IRLP.RefConnMon-linux-arm.zip) |
| Raspberry Pi, 64-bit OS (`uname -m` shows `aarch64`) | [IRLP.RefConnMon-linux-arm64.zip](https://github.com/Russell-KV4S/IRLP.RefConnMon/releases/latest/download/IRLP.RefConnMon-linux-arm64.zip) |
| Anything else .NET 10 runs on (Windows on ARM, macOS, Alpine) | [IRLP.RefConnMon-any.zip](https://github.com/Russell-KV4S/IRLP.RefConnMon/releases/latest/download/IRLP.RefConnMon-any.zip), start it with `dotnet IRLP.RefConnMon.dll` |

Every version needs the free [.NET 10 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). On a 32-bit Raspberry Pi, install it with Microsoft's `dotnet-install` script; the note inside that zip explains how.

## Quick start
1. Install the .NET 10 Runtime and unzip the program into its own folder.
2. Edit `IRLP.RefConnMon.dll.config` in that folder (see **Settings** below).
3. For Telegram, follow [Telegram Setup](https://github.com/Russell-KV4S/IRLP.RefConnMon/wiki/Telegram-Setup).
4. Run it once by hand to check it works, then schedule it (see **Running on a schedule**).

The first run for each reflector just records who is connected; you'll get messages on later runs when that changes.

## Settings
All settings are in `IRLP.RefConnMon.dll.config`. For yes/no settings use `Y` or `N`. For lists, separate entries with commas.

| Setting | What it does |
|---|---|
| `Reflectors` | Reflector numbers to watch, e.g. `9109,0091` |
| `Unattended` | `N` waits for a key press before closing (for running by hand); set `Y` when it runs on a schedule |
| `StatusEmails` | `Y` emails you when a station connects or disconnects |
| `EmailError` | `Y` emails you when the program hits an error |
| `TelegramStatus` | `Y` sends a Telegram message when a station connects or disconnects |
| `TelegramError` | `Y` sends a Telegram message when the program hits an error |
| `BotToken`, `DestinationID` | Your Telegram bot token and chat id ([Telegram Setup](https://github.com/Russell-KV4S/IRLP.RefConnMon/wiki/Telegram-Setup)) |
| `EmailTo`, `EmailFrom` | Email addresses to send to and from (comma list) |
| `SMTPHost`, `SMTPPort` | Your mail server, e.g. `smtp.gmail.com` and `587` (465 also works) |
| `SMTPUser`, `SMTPPassword` | Mail server login. For Gmail, use an [App Password](https://myaccount.google.com/apppasswords), not your normal password |

**Keeping passwords out of the file:** any setting can instead be set as an environment variable named `IRLP_REFCONNMON_` plus the setting name in capitals, e.g. `IRLP_REFCONNMON_SMTPPASSWORD` or `IRLP_REFCONNMON_BOTTOKEN`. The environment variable wins over the file. On Windows: `setx IRLP_REFCONNMON_SMTPPASSWORD "your-app-password"`.

## Running on a schedule
Set `Unattended` to `Y` first.

- **Windows Task Scheduler:** create a task that runs every 1-5 minutes with Program = the full path to `IRLP.RefConnMon.exe`.
- **Linux / Raspberry Pi (cron):** run `crontab -e` and add a line like this (every 2 minutes):
  ```
  */2 * * * * cd /path/to/IRLP.RefConnMon && ./IRLP.RefConnMon
  ```

## Upgrading from 1.x
- Install the .NET 10 Runtime (1.x used .NET Framework 4.8).
- The settings file is now `IRLP.RefConnMon.dll.config` (it was `IRLP.RefConnMon.exe.config`). Copy your values into the new file; the setting names are unchanged.
- Your reflector `.txt` files still work; keep them in the program folder.

## Troubleshooting
- Problems are written to `ErrorLog.txt` in the program folder, with full details.
- The program saves who is connected to each reflector in a file named after it (e.g. `9109.txt`). Delete that file to start fresh for that reflector.
- "Downloaded page looks incomplete; skipping this run" means the IRLP status page didn't load fully. The program skips that run on purpose so you don't get false disconnect messages; the next run normally works.
- For Telegram errors see Step 5 of [Telegram Setup](https://github.com/Russell-KV4S/IRLP.RefConnMon/wiki/Telegram-Setup).

Questions, feature requests or bugs: [open an issue](https://github.com/Russell-KV4S/IRLP.RefConnMon/issues).