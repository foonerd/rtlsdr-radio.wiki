# Scanning

A scan fills the station list. FM and DAB are scanned separately, from the plugin's settings or from the [Station Manager](Station-Manager), which shows the progress. A scan needs the dongle: if a station is playing, Volumio asks whether to stop it first.

## FM scan

A scan measures every channel of the FM band and keeps the ones that are stations.

**How a station is recognised**

- The band is taken in slices of 2 MHz, each at its own gain: the highest at which the signal is not cut off and the tuner is not overloaded (see [Gain, Frequency and Loudness](Gain-Frequency-and-Loudness)).
- A channel counts as a station when
  - it holds more power than the channels next to it,
  - its carrier lies on the channel,
  - the 19 kHz pilot that every stereo station sends stands clear of the noise for the whole time it is listened to,
  - the pilot is still there when the gain is lowered, and
  - where the channel looks like the tuner's mirror of a stronger station, the pilot is still there with the tuner set elsewhere.
- The check with the gain lowered tells stations from the signals a tuner manufactures when a very strong station nearby overloads it. Such signals look like stations, pilot included, but go when the gain is lowered; a station does not.
- The last check is for tuners that deliver every station a second time, weaker, as far on the other side of the frequency they are set to (the E4000; see [Dongles](Dongles#the-e4000s-mirror)). A channel that is largely such a copy of a stronger one is listened to once more with the tuner set half a megahertz beside it: a station is still there, by the same measure as before (the pilot, and its weakest moment); a copy has moved away with the tuning. A station that had a copy lying on it is kept, with the reception level it shows by itself. With other tuners the check finds nothing to look at and costs no time.
- Each station found is given a reception level from 1 to 5, the same measure the player shows while a station plays.

```mermaid
flowchart TD
    channel["A channel of the FM band"] --> power{"More power than<br/>the channels beside it?"}
    power -- "no" --> none["Not a station"]
    power -- "yes" --> carrier{"Carrier on<br/>the channel?"}
    carrier -- "no" --> none
    carrier -- "yes" --> pilot{"Stereo pilot above the noise<br/>by the sensitivity setting?"}
    pilot -- "no" --> none
    pilot -- "yes" --> again{"Pilot still there<br/>at a lower gain?"}
    again -- "no" --> ghost["Made in the tuner by a<br/>strong station nearby: not listed"]
    again -- "yes" --> mirror{"Largely the mirror of a<br/>stronger station?"}
    mirror -- "no" --> station["A station: listed<br/>with its reception level"]
    mirror -- "yes" --> moved{"Pilot still there with<br/>the tuner set elsewhere?"}
    moved -- "no" --> copy["The tuner's mirror of<br/>another station: not listed"]
    moved -- "yes" --> station
    station --> rds{"Strong enough<br/>for RDS?"}
    rds -- "yes" --> code["Listened to for its RDS code,<br/>which finds its name and logo"]
    rds -- "no" --> later["Name and logo follow<br/>when the station is played"]
```

**Names and RDS**

Stations received well enough for RDS (the pilot about 36 dB above the noise) are then listened to for up to four seconds each, for their RDS programme code. It is what a station's name and logo are found by. A station whose code is already kept is not listened to again; a weaker station tells its code while it is played. Until a name is known, a station is listed as "FM" and its frequency.

**How long it takes**

About half a minute on a Raspberry Pi 4 or 5, and a few seconds more for each station strong enough for RDS; longer on the slowest boards. What was measured is written to the player's log, slice by slice.

**What is not found**

A station that sends no stereo pilot (a mono station) is not found by the scan. It can be added by hand in the Station Manager.

### FM Scan Sensitivity

*Settings > FM Radio Settings > FM Scan Sensitivity* is how far the pilot must stand above the noise:

| Setting | Pilot above the noise | Finds |
| --- | --- | --- |
| Conservative | +15 dB | very strong stations only |
| Moderate | +10 dB | strong stations |
| Balanced (recommended) | +8 dB | stations with good reception |
| Sensitive | +5 dB | all reasonable stations |
| Very Sensitive | +3 dB | faint stations too; some of them come and go between scans |

### What a rescan does to your list

- Stations you named, marked as favourite, hid, deleted, added by hand or played stay as they are, whether the scan finds them or not.
- A station an earlier scan listed, that this scan looked for and did not find, and that you never touched, is removed. The scan says how many.
- New stations are added.

### FM regions

*Settings > FM Radio Region* sets the band, the channel raster and the de-emphasis in one choice:

| Region | Band | Raster | Broadcast pre-emphasis |
| --- | --- | --- | --- |
| Europe (default) | 87.5 to 108 MHz | 100 kHz | 50 µs |
| Americas | 88 to 108 MHz | 200 kHz | 75 µs |
| Japan | 76 to 95 MHz | 100 kHz | 50 µs |
| East Asia | 88 to 108 MHz | 200 kHz | 50 µs |
| Australia/Oceania | 87.5 to 108 MHz | 200 kHz | 50 µs |
| Italy | 87 to 108 MHz | 50 kHz | 50 µs |
| OIRT/Russia legacy | 65.8 to 74 MHz | 30 kHz | 50 µs |
| Custom | set by hand | set by hand | de-emphasis as a switch |

**FM Scan Offset** shifts the raster. With 200 kHz spacing the scan looks at 88.0, 88.2, 88.4 ... by default; where stations sit at 88.1, 88.3, 88.5 ... set the offset to 100 kHz. It applies in every region.

Every region applies de-emphasis on reception; in the Custom region it is a switch. The receiver's de-emphasis filter has one time constant, 75 µs. On broadcasts made with 50 µs pre-emphasis the result is a slightly softer treble (about 3 dB at 10 kHz) than the broadcast intends.

## DAB scan

A DAB scan steps through the channels of Band III (5A to 13F). On each it tries to synchronise to an ensemble, and where it succeeds it lists every audio service the ensemble carries, with its name, identifiers, bit rate and whether it is DAB or DAB+.

- It takes about three minutes.
- The gain is measured on each channel, and the frequency error of the dongle is found on each channel; nothing has to be set.
- Stations are listed under their ensemble (multiplex) and in one flat list.

### What a rescan does to your list

- A station found again keeps everything you set for it (name, favourite, hidden, notes, play count, logo) and takes over what the broadcaster changed (its broadcast name, bit rate, DAB or DAB+).
- New services are added.
- A station that is not found is kept. Nothing is removed by a DAB scan; services that have left the air can be deleted in the Station Manager.

### Service names

A DAB station is identified by its channel and service identifier, and addressed by the name the ensemble transmits, which is padded to sixteen characters and may differ from the brand name ("BBC Radio1" for the station known as "BBC Radio 1"). The name you see can be changed in the Station Manager without affecting this.

## Before you scan: the antenna

A scan can only list what the antenna delivers. If few or no stations are found, see [Antennas](Antennas) and use the [Antenna Positioning Tools](Antenna-Positioning-Tools) to find a good place and direction first.
