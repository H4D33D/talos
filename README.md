<p align="center">
  <img src="images/talos-logo.png" alt="Talos Logo" width="300" height="300">
</p>

<h1 align="center">Talos</h1>

<p align="center">
  <b>A touchscreen home hub for a Raspberry Pi.</b><br><br>
  <img height="30" src="https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=flat&logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
  <img height="30" src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat&logo=python&logoColor=white" alt="Python 3.9 or newer">
</p>

<p align="center">
  <b><a href="https://h4d33d.github.io/talos/static/">Try The Live Browser Demo</a></b>
</p>

---

Talos sits on a Pi with a touchscreen and tells you what's going on at a glance: who's walking past a sensor, whether the light is on, whether it's day or night outside, and how the Pi itself is doing. It locks with a passcode, and Google Home is one tap away.

It's built with the Python standard library and plain HTML, CSS and JavaScript. No frameworks, no accounts, no cloud.

<p align="center">
  <img src="images/talos-demo.gif" alt="The Talos dashboard changing as the sensor reports" width="100%">
</p>

## Why I Built It

I made Talos after having finally played *Cyberpunk 2077: Phantom Liberty*. Ive always loved the dystopian corporate tech asthetic and wanted a bit of that on my own desk.

I also work with my headphones on, so I can't hear anyone come up behind me. Talos watches with a presence sensor and shows it as big colored squares that I can catch out of the corner of my eye, so I know when someone's there without taking my headphones off.

On top of that, I always wanted a Google Home hub for my smart devices, so I don't have to grab my phone. Now I have something I use every single day at my desk.

## The Dashboard

Three panels, each one made to be read from across the room.

<p align="center">
  <img src="images/talos-dashboard.png" alt="The Talos dashboard" width="100%">
</p>

**01 / Channel 01** has two square indicators driven by an Aqara FP300 presence sensor, and the sensor's battery level.

| Indicator | What you see | When |
|---|---|---|
| 1 | **THROTTLE** (red) | someone is moving or standing there right now |
| 1 | **CAUTION** (yellow) | they left less than a minute ago ("12s ago") |
| 1 | **IDLE** (green) | nothing for a while |
| 2 | **BOTTLENECK** (red) | someone has been there 10 seconds or more ("25s elapsed") |
| 2 | **CLEAR** (green) | otherwise |
| both | **NO LINK** (grey) | the sensor isn't reporting |

**02 / Light** has two squares. The first shows the sensor's light reading and turns on above 10 lux. The second is the sky: a pixel sun on blue by day, a pixel crescent and star on black at night, with the time of the next sunset or sunrise. It's worked out on the Pi, so it needs no internet.

**03 / Pi Health** shows CPU temperature and usage, RAM, disk and uptime.

The top bar shows whether the Pi is online, and a lock button that's green while Talos is unlocked and red while it's locked.

## Google Home

Google Home runs in its own window, and a thin nav bar stays on top of it, so one tap always takes you back to the dashboard.

<p align="center">
  <img src="images/talos-google-home.png" alt="A mock-up of a smart-home screen with the Talos nav bar along the bottom" width="100%">
</p>

*Mock-up: a smart-home screen with the real Talos nav bar along the bottom.*

- **Ready when you are:** Google Home opens in the background at start-up, so switching is instant.
- **Hidden, not closed:** it keeps where you were between visits.
- **Auto return:** after a set time without a touch, Talos goes back to the dashboard and locks.
- **Restart button:** one tap in the menu closes Google Home and opens a fresh one.

## The Lock

Talos starts locked, and the dashboard stays live behind the lock. Tap the screen and a keypad opens.

- **Your own passcode:** pick 4, 6, 8 or 12 digits the first time you start it.
- **No Enter key:** it unlocks as soon as you type the last digit. The dots turn green when you're right and red when you're wrong.
- **Backspace:** tap ⌫ to delete a digit, or hold it to clear everything.
- **Slow down guessing:** five wrong tries start a 10-minute break, with a countdown on screen.
- **Auto-lock:** Talos locks itself after two minutes without a touch, and the keypad closes on its own after 30 seconds.

## Quick Access, Settings and the Sleep Clock

The **𐤀** button in the top bar opens Quick Access: Settings, Restart Google Home, fullscreen, Restart Pi, Shut down Pi (with a confirm step), and Lock.

**Settings** has:

- **Brightness:** dims the screen. For now this darkens the picture and doesn't change the display's real backlight.
- **Sleep mode:** what the clock button does: a big red digital clock, a plain black screen, or screen off.
- **Google Home idle return:** how long before Talos goes back to the dashboard.
- **Auto-lock:** how long before it locks.
- **Change passcode.**

Tap the clock in the top bar for the sleep screen. Tap anywhere to wake it.

## How It Works

```
Zigbee sensor ──► zigbee2mqtt ──► MQTT ──► server.py ──► /api/status ──► the page
Linux /proc, /sys ─────────────────────────┘    ▲
Sun position (location + time) ─────────────────┘
```

- A small Python server (`server.py`) listens to the sensor over MQTT, works out what the readings mean, and serves one JSON endpoint. The page asks for it once a second.
- A stored (retained) MQTT message gives lux and battery at start-up, but never counts as motion.
- Sunrise and sunset use the NOAA solar equations, with no API call.
- `app.py` is the window on the Pi's screen. It shows the dashboard, brings Google Home to the front, and keeps the nav bar on top of it.
- The live demo works because `demo.js` answers the same `/api/...` calls in your browser with made-up data.
- Unit tests cover the sensor rules, the sun maths, the Pi health readings and the lock.

The full walkthrough is in [CODEBASE.md](CODEBASE.md).

## Privacy & Your Files

No accounts, no cloud. Everything stays on the Pi.

```
/opt/talos-dashboard/                    ← the program

/var/lib/talos-dashboard/lock.json       ← your passcode (as a salted hash) and settings

/var/backups/talos-dashboard/            ← a copy of the old version, saved by each update
```

- **Passcode:** never stored as you typed it. Only a salted PBKDF2-SHA256 hash is saved, in a file only the Talos service can read.
- **Sensor data:** it stays on your home network, and the latest values are only kept in memory.
- **Touches:** only the time of the last touch is tracked, so Talos knows when to return from Google Home.
- **Pi controls:** restart, shut down and screen off run through one fixed helper that `sudo` allows for just those three actions, and the server refuses them while Talos is locked.
- **What goes online:** Google Home, which uses your own Google login, and a ping to `1.1.1.1` every few seconds for the online indicator.

## Run It

Needs Python 3.9 or newer.

**Try it on any computer.** This starts Talos with a fake sensor and fake Pi stats, so you can see everything:

```bash
python3 server.py --demo
```

Then open http://127.0.0.1:8090 in your browser. The demo keeps its own passcode, separate from a real install.

**Run the tests:**

```bash
python3 -m unittest discover -s tests -t .
```

**Install on a Raspberry Pi.** This needs zigbee2mqtt and Mosquitto already running, with the sensor named `aqara_sensor`. The installer is written for my own setup (the Pi user name is set inside `install.sh`), so check it before running it on yours. Set your latitude and longitude near the top of `server.py` for sunrise and sunset. Then run:

```bash
sudo bash install.sh
```

This installs what Talos needs, backs up any older version, starts the Talos service, and opens the Talos window.

**Hardware:** Raspberry Pi 4 · 1280×800 touchscreen · Zigbee USB coordinator · Aqara FP300

## Roadmap

- [x] Live browser demo
- [ ] Real screen brightness, using the display's backlight
- [ ] Door-open tracking, with an alert to my phone
- [ ] Sound

## Credits

Talos is built with Python, GTK and WebKit, and talks to [zigbee2mqtt](https://www.zigbee2mqtt.io) and [Mosquitto](https://mosquitto.org). It uses two fonts, both free and open source under their own licenses (included in `static/`):

- [Noto Sans Phoenician](https://fonts.google.com/noto/specimen/Noto+Sans+Phoenician): the 𐤀 button
- [DSEG7](https://www.keshikan.net/fonts-e.html): the digital sleep clock