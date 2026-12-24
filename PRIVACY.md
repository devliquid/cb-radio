# Breaker 40 CB: privacy policy

_Last updated: December 24, 2026_

Breaker 40 CB is a push-to-talk radio app for Android, Windows and Linux. This page explains what it does with your information. The short version: it has no accounts, no ads and no tracking, and it doesn't keep recordings.

## What the app sends, and where

- **Your voice, only while you hold the talk button.** The app records from the microphone only while you press PUSH TO TALK (or the talk key on a computer). That sound goes straight to the base station you're connected to, which passes it live to the other radios on the same channel and then forgets it. Nothing is recorded or saved, either on the base station or in the app.
- **Your handle and channel.** The handle you type in SETUP (a nickname, not your real name unless you choose that) and the channel you're tuned to go to the base station, so the other radios can show who is talking. The base station keeps them only while you're connected.
- **Your IP address.** Like any internet connection, the base station and the company that hosts it can see your IP address. The base station doesn't log it. Since version 1.2.3 the default base station (`cb.kb3dprints.com`) runs on our own server, rented from [DigitalOcean](https://www.digitalocean.com), and the web server in front of it keeps no access logs. The base station that versions up to 1.2.2 used, on [Render](https://render.com), was shut down on December 20, 2026.
- **Update checks.** When you open SETUP or tap Check for updates, the app asks GitHub which version is the latest. GitHub sees that request under its own [privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
- **The optional bleeper (Windows and Linux).** If you turn on Bleep curse words, the app downloads its speech files once from GitHub, which sees that request under the same privacy statement. After that it works entirely on your device: it listens to incoming voices to find the words, sends nothing anywhere and keeps no recordings.

## Reports

If you report someone, the base station writes a line to its log with both handles, the channel, the reason and the time. To count reports from different people, it keeps the internet addresses involved in memory for 30 minutes (longer only while a radio is off the air), and forgets them when it restarts. Muting someone happens only on your device.

## Other base stations

In SETUP you can connect to a different base station, for example one a friend runs. That base station is run by whoever set it up, not by us, and they decide what it logs. Addresses starting with `ws://` aren't encrypted; the default one (`wss://`) is.

## What stays on your device

Your settings (handle, channel, volume, theme, the handles you muted and so on) are saved on your phone or computer. They never leave it, except the handle and channel as described above. Uninstalling the app deletes them.

## What the app doesn't do

- No accounts, sign-in, email address or phone number.
- No ads, analytics, tracking or selling of data.
- No location, contacts, photos or files.
- No recordings: there's nothing to delete because nothing is kept.

## Other people on the air

Anyone on the same base station and channel can hear what you say, like a real CB radio. Don't say anything you wouldn't want strangers to hear.

## Children

The app isn't made for children under 13, and we don't knowingly collect information from them.

## Changes and questions

If this policy changes, the new version will be posted here with a new date. Questions: open an issue at <https://github.com/devliquid/cb-radio/issues>.
