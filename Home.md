# FM/DAB Radio for Volumio

**FM/DAB Radio** (`rtlsdr_radio`) is a plugin for [Volumio](https://volumio.com) 4 that turns an inexpensive RTL-SDR USB dongle into an FM and DAB/DAB+ radio. Stations appear in Volumio's music library and play through Volumio's own audio output, so volume, DSP and multiroom apply to the radio as they do to everything else.

## What it does

- **FM and DAB/DAB+ reception** with one USB dongle and an antenna.
- **Scans that find the stations by measuring them**: the FM band is surveyed channel by channel and stereo stations are told apart from noise and from signals an overloaded tuner invents; a DAB scan lists every service of every ensemble it can decode.
- **No tuning by hand**: the receiver gain is measured for each station, and the frequency error of the dongle's crystal is found and followed automatically, so cheap dongles need no correction value.
- **What is on air**: station name, programme text (RDS on FM, DLS on DAB), the pictures a DAB station sends, station logos published by the broadcasters, and album artwork looked up from the song the station names.
- **A Station Manager** in the browser: rename, mark as favourite, hide and delete stations, choose logos, import and export CSV, make and restore backups, position the antenna, and update the plugin.
- **Eleven languages**, following Volumio's language setting.

## How it fits together

```mermaid
flowchart LR
    antenna(["Antenna"]) --> dongle["RTL-SDR dongle<br/>(USB)"]

    subgraph player["Volumio player"]
        direction LR
        subgraph receivers["Receiver programs"]
            direction TB
            fm["fn-rtl_fm<br/>FM receiver"]
            rds["fn-redsea<br/>RDS decoder"]
            dab["fn-dab<br/>DAB/DAB+ decoder"]
            tools["fn-rtl-gain, fn-dab-scanner<br/>gain measurement and scans"]
        end
        plugin["FM/DAB Radio plugin<br/>stations, playback, metadata"]
        manager["Station Manager<br/>web page on port 3456"]
        volumio["Volumio<br/>music library, queue, player screen"]
        output["Volumio audio output<br/>volume, DSP, multiroom"]
        data[("Station list, logos,<br/>backups, settings")]
    end

    browser(["Browser on your network"])
    internet(["Internet:<br/>station logos, album artwork, updates"])

    dongle --> fm
    dongle --> dab
    dongle --> tools
    fm --> rds
    fm -- "audio" --> output
    dab -- "audio" --> output
    rds -- "name, text" --> plugin
    dab -- "text, pictures" --> plugin
    tools -- "stations, gain" --> plugin
    plugin <--> volumio
    plugin <--> manager
    plugin <--> data
    manager <--> browser
    plugin <--> internet
```

The dongle feeds the plugin's receiver programs. Sound goes to Volumio's audio output; names, text and pictures go to the plugin, which hands them to Volumio's library and player screen and keeps the station list. The Station Manager is the plugin's own web page.

## Where to start

| If you want to | Read |
| --- | --- |
| Know what to buy | [Dongles](Dongles) and [Antennas](Antennas) |
| Install the plugin and hear the first station | [Installation](Installation), then [Getting Started](Getting-Started) |
| Understand what a scan does and why a station is or is not found | [Scanning](Scanning) |
| Organise stations, logos and backups | [Station Manager](Station-Manager) |
| Fix something that does not work | [Troubleshooting](Troubleshooting) |
| Look up a setting | [Settings Reference](Settings-Reference) |
| Drive the plugin from a script | [Station Manager API](Station-Manager-API) |

## All pages

**Using the radio**
- [Installation](Installation)
- [Getting Started](Getting-Started)
- [Playing Radio](Playing-Radio)
- [Scanning](Scanning)
- [Gain, Frequency and Loudness](Gain-Frequency-and-Loudness)
- [Artwork and Metadata](Artwork-and-Metadata)
- [Station Logos](Station-Logos)

**Managing it**
- [Station Manager](Station-Manager)
- [CSV Import and Export](CSV-Import-and-Export)
- [Backup and Restore](Backup-and-Restore)
- [Updating the Plugin](Updating-the-Plugin)
- [Settings Reference](Settings-Reference)

**Hardware**
- [Dongles](Dongles)
- [Antennas](Antennas)
- [Antenna Positioning Tools](Antenna-Positioning-Tools)
- [Antenna Design Guide](Antenna-Design-Guide)

**Help**
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

**Reference**
- [Station Manager API](Station-Manager-API)
- [Test Setup](Test-Setup)
- [Building from Source](Building-from-Source)
- [Changelog](Changelog)

## Requirements at a glance

- Volumio 4 (Bookworm) on a Raspberry Pi (any model the Volumio Pi image runs on) or an x86-64 computer.
- An RTL-SDR USB dongle with an RTL2832U chip. Dongles with R820T, R820T2 and R828D tuners are measured and known to work; see [Dongles](Dongles).
- An antenna for the FM band (76 to 108 MHz depending on the region) and/or DAB Band III (174 to 240 MHz).

## Licence and credits

The plugin is licensed under GPL-3.0. It builds on [rtl-sdr](https://github.com/osmocom/rtl-sdr), [dab-cmdline](https://github.com/JvanKatwijk/dab-cmdline) and [redsea](https://github.com/windytan/redsea). The gain measurement owes its starting point to an SNR measurement script by Wheaten of the Volumio community.

Questions and reports are welcome in the [community thread](https://community.volumio.com/t/plugin-fm-dab-radio-rtl-sdr/74311).
