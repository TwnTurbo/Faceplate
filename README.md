# Faceplate

**Give your volume a new face.**

Faceplate is a skinnable volume and media popup for Windows 11. Press a volume or media key and a little retro player appears with your song, cover art, controls and a live visualiser. A few seconds later, it gets out of your way.

![Faceplate's Yako skin, styled like a 90s car stereo](docs/screenshots/yako-amber.png)

## Why?

Windows 10 had a great little flyout. You changed the volume, and it showed you what was playing, with buttons to pause or skip. Then Windows 11 took it away, for reasons nobody has ever satisfactorily explained to me.

So I built my own. And since I was already there, I borrowed the best idea from Winamp: software should be allowed to look *fun*.

The name comes from the swappable front panel on old car stereos. Same player, new face.

## Skins

Every skin has its own controls, visualiser and colour options.

### Yako
A late-night 90s car stereo with a dot-matrix display and a proper volume dial, made to resemble simple 90s retro headunits. Comes in a range of themes such as Champagne, Midnight, Figaro, Rally and Bordeaux

| | |
|---|---|
| ![Yako in Champagne](docs/screenshots/yako-amber.png) | ![Yako in blue](docs/screenshots/yako-blue.png) |

### Kurzwelle
A vintage shortwave radio. The tuning scale is the visualiser and progress bar. The light behind the dial also syncs to bass/beat kicks. Taken inspiration from classic shortwave radios youd find in classic american muscle cars. Options are Walnut, Ivy, Oxblood, Petrol and Ebony 

| | |
|---|---|
| ![Kurzwelle in walnut](docs/screenshots/kurzwelle-walnut.png) | ![Kurzwelle in Petrol](docs/screenshots/kurzwelle-teal.png) |

### Ticket
A gig ticket, badly printed on purpose for true immersion. The barcode is the progress bar, with the dots behind acting as a visualiser. Available in Flouro pink, Tangerine, Citron, Spearmint and Blackout.

| | |
|---|---|
| ![Ticket in cream and blue](docs/screenshots/ticket-light.png) | ![Ticket in black and pink](docs/screenshots/ticket-dark.png) |

### Factory
Needle meters, chunky buttons and a knife switch, on a control panel that comes straight from COD Zombies. The knife switch acts as a mute button, with the dials syncing to volume level and audio waves. Variants come in Machine green, Bare steel, Signal yellow, Red oxide and Dynamo blue. 

| | |
|---|---|
| ![Factory in green](docs/screenshots/factory-green.png) | ![Factory in rust red](docs/screenshots/factory-red.png) |

### Knitted
Your music, as a jumper. Because why not? Buttons are... buttons, and the progress bar is a little needle that sows in a line of wool as the song plays. The whole thing also unravels on animation play/startup. Anyway, jumper options are Fisherman, Oatmeal, Grandad, Bubblegum and Ugly Christmas!

| | |
|---|---|
| ![Knitted in navy](docs/screenshots/knitted-navy.png) | ![Knitted in pink](docs/screenshots/knitted-pink.png) |

### Lode
A polished slab of stone, split by a single crack of metal. The metal pours in as the song plays, and the crack splits wider with the music, lighting up the stone around it. The sleek, modern one of the bunch. Every option is a different stone: Luxury (white marble and gold), Earth (a foggy forest in sage green), Lava (cooling rock, magma and embers), Minimalist (black glass and gold) and Ocean Depths.

| | |
|---|---|
| ![Lode in Lava](docs/screenshots/lode-lava.png) | ![Lode in Ocean Depths](docs/screenshots/lode-ocean.png) |

## Features

- Opens when you press a volume or media key, then hides itself
- Works with Spotify and other apps that support Windows media controls
- Play, pause, stop and skip
- Working volume dials and mute
- Visualisers that react to your actual audio
- The window can be resized, shown permanently and started with Windows
- Option to also hide the existing Windows volume bar, or keep it visible
- Six skins, each with several colour options (More coming...)
- No Spotify login or API key needed!

## Install

1. Download the latest `setup.exe` from the [Releases](../../releases) page.
2. Run it.
3. Play something!

Faceplate isn't code signed (yet), so Windows may say it "protected your PC". If you're happy to continue, click **More info**, then **Run anyway**. If Smart App Control is turned on, it may block the app completely.

Right-click the tray icon to change settings (located by the little arrow "^" in the bottom right of your desktop taskbar - then look for the little stereo icon!)

## Build it yourself

You'll need [Node.js](https://nodejs.org), [Rust](https://rustup.rs) and the [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with "Desktop development with C++".

```powershell
npm install
npm run tauri dev
```

To build the installer:

```powershell
npm run tauri build -- --bundles nsis
```

## Built with

[Tauri 2](https://tauri.app), Rust and TypeScript

## Inspired by

- **Winamp**, for proving a media player can have a personality
- **The Windows 10 media flyout**, gone but not forgotten

Faceplate is a personal project. It isn't affiliated with or endorsed by Microsoft or Winamp.
