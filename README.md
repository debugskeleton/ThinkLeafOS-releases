# ThinkLeaf OS

**A calm, pocket e-paper companion for daily brain exercise: less phone scrolling, more thinking.**

ThinkLeaf OS is the operating system for the **Waveshare ESP32-S3-ePaper-3.97**, a small battery-powered board with
an 800×480 black-and-white e-paper screen, a scroll wheel, a microphone and speaker, motion and climate sensors and a
microSD slot. It turns the board into an always-on device you pick up for a few minutes of learning games, then put
down: no notifications, no feed, a screen that's easy on the eyes and shows your progress even while it sleeps.

**Newest version: 1.150**. This repository holds the newest build only; ThinkLeaf checks it for updates by itself.

<table>
<tr>
<td align="center"><img src="screenshots/02-home.png" width="180" alt="Home"><br><sub><b>Home</b>: your pinned apps</sub></td>
<td align="center"><img src="screenshots/03-today.png" width="180" alt="Today"><br><sub><b>Today</b>: daily goals and streak</sub></td>
<td align="center"><img src="screenshots/05-vocabulary-question.png" width="180" alt="Vocabulary"><br><sub><b>Brain games</b> that adapt to you</sub></td>
<td align="center"><img src="screenshots/24-standby.png" width="180" alt="Standby"><br><sub><b>Standby</b>: pictures, clock, progress</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/15-weather.png" width="180" alt="Weather"><br><sub><b>Weather</b> and rain radar</sub></td>
<td align="center"><img src="screenshots/27-pictures.png" width="180" alt="Pictures"><br><sub><b>Pictures</b> and slideshows</sub></td>
<td align="center"><img src="screenshots/18-ai-chat.png" width="180" alt="AI chat"><br><sub><b>AI chat</b> by voice</sub></td>
<td align="center"><img src="screenshots/20-clock.png" width="180" alt="Clock"><br><sub><b>Clock</b> with alarms</sub></td>
</tr>
</table>

<sub>Screenshots from ThinkLeaf OS's simulator at the panel's real size.</sub>

## What it's for

- **A daily habit of brain exercise.** Six games (Vocabulary, Math, Facts, Memory, Comprehension and Reasoning) each
  set your level from 1 to 10 as you play and give you a daily goal. Meet every goal to win the day and keep a streak.
  Today shows your goals, the last 30 days and, for each game, your level and accuracy today, this month, this year
  and all time.
- **Something calm to keep on the desk.** In standby it shows your own pictures with a large clock and today's
  progress, using almost no power.
- **A few useful tools without a phone:** weather, a clock with alarms, pictures, recordings and a voice AI chat.

## Features

| | |
|---|---|
| **Brain games** | Vocabulary (4,200 words with pronunciation), Math (sums to equations and word problems), Facts (true or false), Memory (lists to recall), Comprehension (short passages with questions) and Reasoning (sequences, odd one out, rules, logic). Wrong answers show the right one and why. New questions can be downloaded around your level |
| **Today** | A goal per game, a 30-day record, streaks, and a statistics page per game (level, today's goal, accuracy over time) |
| **Pictures** | Your pictures from the microSD card in 4 shades of grey, with thumbnails, folders, sorting and a slideshow; turns with the board |
| **Weather** | Now, the next 24 hours and 7 days, plus an animated rain radar on a map |
| **AI chat** | Ask by voice and read the answer; every chat is saved to the card (needs a free Groq API key) |
| **Clock** | The time and date, alarms that can even turn ThinkLeaf on, a timer and an hourly chime |
| **Audio** | Record with the microphone and play recordings |
| **Files** | Browse, move and delete files on the card; a text reader |
| **Battery** | Charge, time left, history graph |
| **Card apps** | Extra apps that run from the microSD card, such as Marble maze (tilt the board to roll a marble through a maze; a Today game), Fish tank, Jokes, Stopwatch and sensor readouts |
| **Web page** | Set up Wi-Fi, settings, goals, the weather location, manage the card's files and install updates from a phone or computer at http://thinkleaf.local |
| **Updates** | The Updater app checks this repository and installs new versions over Wi-Fi, keeping your settings |

## What you need

- A **Waveshare ESP32-S3-ePaper-3.97** board (ESP32-S3, 16 MB flash, 8 MB PSRAM) with its battery.
- A **microSD card** formatted FAT32 (optional, recommended: pictures, apps, recordings, chats).
- Wi-Fi for the weather, updates, the AI chat and new questions. Everything else works offline.

## Installing and updating

Each version comes as three files; only the newest version is kept here.

| File | Use it for | Keeps settings and Wi-Fi |
|---|---|---|
| `ThinkLeafOS-1.150-update.bin` | Updating over Wi-Fi: the **Updater** app installs it by itself, or upload it on ThinkLeaf's web page (Updater > Upload and install) | Yes |
| `ThinkLeafOS-1.150-usb.bin` | Updating over USB, for a board that already runs ThinkLeaf OS | Yes |
| `ThinkLeafOS-1.150-usb-blank-board.bin` | A brand-new or erased board: the first installation | No (erases them) |

**Over USB** (Windows, macOS or Linux), with [esptool](https://docs.espressif.com/projects/esptool/) (`pip install esptool`):

1. Connect the board with a USB-C data cable. If it isn't found, hold **BOOT** while pressing **PWR** (or plugging in).
2. Run the command for your file. Write each file at the address shown, and no other:
   ```
   esptool.py --chip esp32s3 write_flash 0x0 ThinkLeafOS-1.150-usb-blank-board.bin
   esptool.py --chip esp32s3 write_flash 0xe000 ThinkLeafOS-1.150-usb.bin
   ```
   Add `--port COM5` (Windows) or `--port /dev/ttyACM0` (Linux) if esptool can't find the board by itself.
3. Restart the board. With no saved Wi-Fi, ThinkLeaf starts a hotspot called **ThinkLeaf-Setup** and shows a QR code:
   scan it with your phone to choose your network.

## Feedback, bugs and feature requests

ThinkLeaf OS's source code isn't public, but this repository is the place to talk about it:

- **[Report a bug](../../issues/new?template=bug_report.yml)**: what happened, the version (Updater app) and, after a
  crash, `/logs/errors.txt` from the card.
- **[Request a feature](../../issues/new?template=feature_request.yml)**: a new game, app or change you'd like.
- **[Ask a question or share an idea](../../discussions)** in Discussions: how to do something, what you'd
  like to see one day, or how you use your ThinkLeaf.
- Browse the **[open issues](../../issues)** first, and add a 👍 to the ones you'd like too.

## Licence

All rights reserved: the files here may only be installed on your own device. See [LICENSE](LICENSE), which also
lists the third-party software inside the firmware and its licences.
