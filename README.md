# Breaker 40 CB

A CB radio for Windows, Linux and Android, with the 40 CB channels plus the 10 and 12 meter bands (120 channels). Pick a channel, hold the mic button (or the Space bar), and talk to everyone else on that channel who is running the app.

![radio](icon.png)

## Downloads

**Android:** get it on [Google Play](https://play.google.com/store/apps/details?id=com.breaker40.cb) (Android 7 or newer).

**Windows and Linux:** get them from the [Releases page](https://github.com/devliquid/cb-radio/releases/latest).

| File | What it is |
|---|---|
| `Breaker40-CB-Setup-<version>.exe` | Windows: the radio, as an installer |
| `Breaker40-CB-Portable-<version>.exe` | Windows: the radio as one file that runs without installing |
| `Breaker40-BaseStation.exe` | Windows: the base station |
| `Breaker40-CB-<version>-linux-x86_64.AppImage` | Linux: the radio as one file for any distro (`-arm64` for ARM) |
| `breaker40-cb_<version>_amd64.deb` | Linux: the radio for Ubuntu, Debian and Mint (`_arm64` for ARM) |
| `Breaker40-BaseStation-linux-x64` | Linux: the base station (`-arm64` for ARM, such as a Raspberry Pi 4 or 5 on a 64-bit OS) |

**On Linux:**
- **AppImage:** run `chmod +x Breaker40-CB-*.AppImage`, then double-click it or run `./Breaker40-CB-*.AppImage`. If it says FUSE is missing, install it (`sudo apt install libfuse2t64`, or `libfuse2` on Ubuntu 22.04 and older), or run it with `--appimage-extract-and-run`.
- **.deb:** run `sudo apt install ./breaker40-cb_*.deb`. It shows up in the app menu as Breaker 40 CB, or you can run `breaker40-cb` from a terminal. It installs to `/opt/Breaker40CB`.
- **Base station:** run `chmod +x Breaker40-BaseStation-linux-x64`, then `./Breaker40-BaseStation-linux-x64`. It works the same as the Windows exe (see [The base station exe](#the-base-station-exe)). Ports below 1024 need root, so stick to ports like 7140.

**On Android:**
- Install **Breaker 40 CB** from [Google Play](https://play.google.com/store/apps/details?id=com.breaker40.cb).
- The first time it opens, allow the microphone. Without it you can listen but not talk.
- The phone version stands the radio on its end and puts a big **PUSH TO TALK** button under it in place of the mic. Hold it to talk; the phone buzzes when you key up. To put the button at the top of the screen, or in the middle of the radio between the display and the controls, use **SETUP → Look → Push-to-talk button**. Every theme has its own phone look.
- A phone can't be the base station, and it has no push-to-talk key. Everything else is the same, and it talks to desktop radios on the same base station.
- Google Play keeps it up to date. **SETUP → Check for updates** tells you when a newer version is out and opens its Play page. Your settings stay.

## What's on the radio

| Control | What it does |
|---|---|
| **CHANNEL ▲ / ▼** | Channel up and down, 1–40 on the band you're on. Hold to keep going. The Up and Down arrow keys and the mouse wheel work too. |
| Band screen | Shows the band you're on (10, 11 or 12 meter) and its frequency range. |
| **BAND** switch: 10 / 11 / 12 | Picks the band, each with its own 40 channels (120 in all). **11 m** is CB, 26.965–27.405 MHz. **10 m** is 28.305–28.695 MHz in 10 kHz steps. **12 m** is 24.890–24.9875 MHz in 2.5 kHz steps. You only hear people on the same band and channel. |
| **VOLUME** | Speaker volume. |
| **SQUELCH** | Turn it all the way down to hear open-band static, with faint far-away voices under it now and then (and faint Morse code on 12 meter), like skip on a real radio. They're only background sounds. Turn it up for silence between transmissions. |
| **USB / OFF / LSB** switch | Sideband. **OFF** is AM, like most CB talk. **USB** and **LSB** are single sideband (upper and lower). Sideband radios only hear each other properly on the same sideband: the other one comes out back to front, an AM radio turns sideband into garble, and a sideband radio hears AM with a carrier whistle. The mode shows next to the frequency. |
| **CLARIFIER** | Fine-tunes single sideband voices. Each sideband station is a little off frequency, so its voice sounds high-pitched or low-pitched until you turn the clarifier to where it sounds natural. Double-click it to centre it. |
| **PUSH TO TALK** | Hold to talk. Holding **Space** does the same. Like a real rig, you can't hear while you're keyed up, and the mic unkeys after 3 minutes. |
| **CH 9 / CH 19** | Jump to the emergency channel or the highway channel on the 11 meter band. |
| **SCAN** | Sweeps the channels on your band and stops on any channel where someone is talking. |
| **ROGER** | Sends a roger beep when you let go of the mic. Pick the sound in SETUP. |
| **ECHO** and slider | Echo mic: everyone on the channel hears your voice repeat. The slider sets how much, from a light slap to a long, ringing echo. Moving it turns echo on. You don't hear your own echo, just like with a real echo mic. |
| Meter | S-meter on receive, RF power on transmit. |
| Band strip | All 40 channels on your band: green means people are listening, red means someone is talking. Click one to tune to it. |
| Display line | Who's talking, how many are on your channel and who you heard last. Click it to mute or report someone. |
| **SETUP** | Everything you can change. See below. |

## SETUP

Each PC keeps its own settings, and they're still there after a restart.

- **Your handle:** the name others see when you talk.
- **Saved base stations:** the list starts with **Breaker 40 (hosted)**, the hosted base station. To add another, type an address, give it a name ("My server", "Home LAN") and click **Save to list**. Picking a station from the list connects to it straight away. **Delete** removes the selected one.
- **Base station address:** starts out as the hosted base station, `wss://cb.kb3dprints.com`, so a new install is on the air right away. To use another one, enter `ws://ip:port`, `wss://domain`, just a domain name (the app adds `wss://`), or just an IP (the app adds port 7140), and click **Connect**.
- **Be the base station:** run the relay on this PC, on any port.
- **Microphone / Speaker:** choose devices, or leave them on Windows default. If a chosen device is unplugged, the app falls back to the default.
- **Mic level and Mic gain:** talk normally and adjust the gain until the level bar sits in the green, below the dashed line. That's the level other people will hear.
- **Roger beep:** pick from 10 built-in sounds (Classic two-tone, Single beep, Two-tone falling, Triple chirp, Bumblebee trill, Sweep up, Sweep down, Morse K, Morse R, Space sweep), or click **Add a WAV file…** to use your own. Your sounds are trimmed, levelled and kept up to 3 seconds, and **Remove** deletes one.
- **Push-to-talk key:** click **Change…** and press any key. Esc cancels. Tab and Enter can't be used because they move around the window.
- **Theme:** **Classic** is the black mobile rig with a hand mic. **Silver base station** is a silver tabletop radio with a desk mic, where the white bar on the mic's base is the push-to-talk. **Army green** and **Army camouflage** are an olive drab field radio (plain, or in woodland camouflage) with green displays and a military handset, whose black bar on the grip is the push-to-talk. **Old tube radio** is a walnut cabinet with a brass name plate, ivory buttons and a warm amber glow, with a chrome microphone on a stand whose brass button is the push-to-talk. **Police scanner** has green backlit LCDs, a rubber keypad, a red and blue light bar that flashes while someone is talking, and a shoulder speaker-mic.
- **Bleep curse words** (Windows and Linux, off at first): bleeps curse words in what you hear, on your own device. Pick the small (8 MB) or large (116 MB) one-time download, and add your own words. It misses some and sometimes bleeps an innocent word; **What it can and can't do…** and the [manual](MANUAL.md) list its limits.
- **Mute and report:** **Heard on the air…** opens the same list as clicking the display line (see [Mute and report](#mute-and-report)).
- **Manual:** how everything on the radio works. Read it in SETUP, or open it as a text document or a PDF. It is also here as [MANUAL.md](MANUAL.md).
- **Updates:** shows this version and the latest one on GitHub. **Check for updates** downloads a newer version, closes the radio, installs it and opens the radio again. That works in the installed Windows app and the Linux AppImage. The portable exe and the `.deb` can't replace themselves, so for those it opens the download page instead.
- **Privacy:** **Privacy policy** opens [PRIVACY.md](PRIVACY.md) in the browser.

## Mute and report

Click or tap the line under the display to open **Heard on the air**: the last people who talked, newest first.

- **Mute** stops this radio playing that handle (voice, carrier and display). It's saved, and **Unmute** undoes it.
- **Report** picks a reason, tells the base station and mutes them. When two different internet addresses report the same radio within 30 minutes, the base station won't let that address transmit for 30 minutes, even after reconnecting. Every report is written to the base station's log.
- Before someone's first transmission, the radio shows the on-the-air rules and asks them to agree.

Behind a proxy, set `TRUST_PROXY=1` so the base station reads the caller's address from `X-Forwarded-For`. Otherwise it uses the connection's own address.

## How people find each other

Every copy of the app connects to one **base station** (a small relay server). Everyone using the same base-station address can hear each other.

**The easy way:** do nothing. Every radio starts out connected to the hosted base station at `wss://cb.kb3dprints.com`, so everyone who installs the app can already hear each other. Radios updated from 1.0.2 or earlier that still had the old default (`ws://localhost:7140`) move to it too, unless that PC is hosting. Radios that still have the retired hosted address from 1.2.2 and earlier move to it by themselves when they update.

**On the same Wi-Fi or LAN:** one person opens SETUP and ticks **Host on port 7140**. The app lists addresses such as `ws://192.168.1.20:7140`. Everyone else enters that address and clicks **Connect**. Allow the app through the Windows Firewall if Windows asks.

**Over the internet, from your own PC:** host as above, then forward TCP port 7140 on your router to that PC. Friends connect to `ws://YOUR-PUBLIC-IP:7140`.

**On your own Windows server: Breaker40-BaseStation.exe.** This is the relay as one file that needs nothing installed. Copy it to the server and double-click it. A console window opens showing the addresses people should enter, plus a line each time someone joins, leaves or changes channel. See [The base station exe](#the-base-station-exe).

**Over the internet, always on, without a Windows server:** run `Breaker40-BaseStation-linux-x64` from the Releases page on a Linux server or a small VPS (see [The base station exe](#the-base-station-exe)).

## The base station exe

`Breaker40-BaseStation.exe` listens on **port 7140** on **every network of the machine** (`0.0.0.0`) unless you change it. There are three ways to change the settings:

1. **While it's running:** type `s` and press Enter. It asks for the port (Enter keeps the current one), then lists the IP choices:
   - `0.0.0.0`: every network on the machine. This is the usual choice.
   - `127.0.0.1`: this machine only, for testing.
   - Each of the machine's own addresses, to listen on just that network.

   It saves your choices and restarts on the new settings. Other commands: `r` restarts, `i` shows the addresses again, `q` quits.
2. **The settings file:** `relay-settings.json` sits next to the exe and is created on first run:
   ```json
   { "port": 7140, "ip": "0.0.0.0" }
   ```
   Edit it and restart the exe. If the exe's folder is read-only, the file goes in `%APPDATA%\Breaker40BaseStation\` instead.
3. **Command-line flags,** handy for a shortcut or a scheduled task:
   ```powershell
   .\Breaker40-BaseStation.exe --port 7155 --ip 0.0.0.0
   .\Breaker40-BaseStation.exe --port 7155 --save    # also write it to the settings file
   ```
   The `PORT` and `HOST` environment variables work too. Flags win over environment variables, and environment variables win over the file.

If the port is taken, or the IP isn't one of the machine's own, the exe explains what's wrong and asks for new settings.

The first time it runs, Windows Firewall asks whether to allow it. Allow it on the networks people will connect from. For people outside your network, forward the port on your router to the server.

To run it with no one logged in, start it at boot with Task Scheduler ("Run whether user is logged on or not") using the flags above. With no console attached it skips the typed menu and just runs.

**On Linux,** the settings file sits next to `Breaker40-BaseStation-linux-x64` the same way, and the flags are the same. To open the port in the firewall on Ubuntu, run `sudo ufw allow 7140/tcp`. To keep it running at boot, save this as `/etc/systemd/system/breaker40.service` (change the path and user to yours):

```ini
[Unit]
Description=Breaker 40 CB base station
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/opt/breaker40/Breaker40-BaseStation-linux-x64 --port 7140 --ip 0.0.0.0
User=breaker40
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then run `sudo systemctl enable --now breaker40`, and use `journalctl -u breaker40 -f` to watch who joins.


## About this repository

This repository holds the downloads, the [manual](MANUAL.md) and the [privacy policy](PRIVACY.md) for Breaker 40 CB. The source code isn't public. To report a problem or ask a question, [open an issue](https://github.com/devliquid/cb-radio/issues).
