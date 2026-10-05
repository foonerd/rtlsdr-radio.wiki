# Gain, Frequency and Loudness

Three things a software radio has to get right before a station sounds as it should: how much the dongle amplifies, whether it is tuned where it believes it is, and how loud the result is. The plugin measures the first two and fixes the third; this page says how, and what the settings do if you want to take over.

## Gain

Gain is the amplification in the dongle's tuner, before the signal is converted to numbers. It is not volume. Too little, and a weak station is lost in the rounding of an eight-bit converter; too much, and the peaks are cut off, or the tuner itself is overloaded.

### Automatic gain (the default)

- **FM**: the gain is measured once per station, when the station is first played, and kept with the station. It is measured again after a week, and at once when another dongle is plugged in, the dongle is moved to another USB port, or the *FM Sample Rate* is changed.
- It is measured on exactly the part of the band the receiver takes in for that station, which is wider than the station and lies to one side of it: 1.4 MHz at the 171 kHz sample rate, 1.9 MHz at 240 kHz, 2.4 MHz at 300 kHz. A strong station anywhere in that part counts, not only one next to the station played.
- **DAB**: the gain is measured every time a station is tuned.
- In both cases the gain is set to the highest step of the tuner at which next to none of the samples touch the ends of the converter's range.

### The overload check (FM)

A very strong station can overload the tuner from outside the part of the band being received, without the converter showing it. The stations near it are then held down, and signals appear that are not on the air: copies of the strong station on other frequencies, complete with stereo pilot.

So for FM the tuner is checked as well. The part of the band in view is compared with how it looks at a gain 20 dB lower, where the tuner has room to spare, and the highest gain is taken at which it still looks the same. Where the answer lies right next to that reference, the reference is checked in its turn against one further down.

"Looks the same" is judged by the stations themselves: those that are there at both gains show how much the gain really changed, and a signal that changes by 6 dB more or less than they do was made in the tuner. The names of the tuner's gain steps are not relied on. They are not always true: on an E4000 tuner the step named 29 to 34 dB adds 0.1 dB, and the one named 34 to 42 dB adds 6.3. Only one thing is still read from the names: if all stations rise by 12 dB less than the names say, the tuner is holding them all down.

Some tuners (the E4000) leave noise of their own around the exact frequency they are set to. It does not change with the gain and is not a signal; 25 kHz either side of that point is left out of the comparison.

The FM scan adds a second defence: every candidate station is looked at once more at a lower gain, for as long as the first time. A real station keeps its pilot; a signal made in the tuner loses it (it falls by more than 10 dB to less than a plain pilot, or is not there at all) and is not listed. Beside a very strong station, where the tuner is driven hard and makes many such signals, a faint pilot must hold within 3 dB.

### Setting the gain by hand

*Automatic FM gain* and *Automatic DAB gain* in the settings can be switched off; the *FM Gain* and *DAB Gain* fields (0 to 100) are then used. Lower the gain if the audio is distorted or stations appear where there are none; raise it if there is no signal. With automatic gain there is normally no reason to.

## Frequency correction (PPM)

A dongle is tuned by a crystal, and a cheap crystal is off: typically by 40 to 60 parts per million, which at DAB frequencies is 9 to 13 kHz, many times the spacing of a DAB signal's carriers. It also drifts by a few ppm as the dongle warms up.

The DAB decoder and the DAB scan measure this error themselves and follow it:

- When the signal is not found where it should be, the decoder reads where the band actually lies and moves there.
- It then sets the frequency exactly and keeps following it while the station plays.
- The same crystal also sets the dongle's sample clock; the decoder follows that as well.

```mermaid
flowchart TD
    start(["The decoder starts on a channel"]) --> gain["It measures the gain"]
    gain --> symbol{"Reference symbol<br/>found?"}
    symbol -- "no" --> band["It reads where the band's power lies<br/>and moves there by whole carriers"]
    band --> symbol
    symbol -- "yes" --> coarse["It sets the frequency<br/>to the nearest carrier"]
    coarse --> fine["It follows the remaining error and the<br/>dongle's sample clock, frame by frame"]
    fine --> sound(["Ensemble and service decoded: sound"])
```

Errors up to 35 kHz either way (about 140 ppm in Band III) are handled this way. **Leave *PPM Correction* at 0.** A value is needed only for a dongle that is further off than that.

### FM tuning correction

FM does not use the *PPM Correction* setting, and needs none: the plugin finds the dongle's error itself.

- A dongle that is off tunes every station off its channel by the same share: 1.4 kHz at 14 ppm, 5 kHz at 51 ppm. An FM station is wide enough to be received all the same, a little off centre.
- An FM scan tells the error from the carriers of the stations it receives well. It takes the middle one and those that agree with it, so that transmitters which are themselves off frequency, alone or a whole network of them, do not count against the dongle. It needs five such stations.
- From an error of 5 ppm (0.5 kHz) the receiver, the gain measurement and later scans are corrected by it. The first scan with a new dongle runs uncorrected and finds its stations all the same.
- The correction is kept for the dongle, by the name and serial number it gives itself. Another dongle is not corrected until a scan has seen it. Dongles that give the same name and serial number (generic sticks all say "00000001") share one correction until the next scan.
- A low-cost crystal moves by several ppm as the dongle warms up (one measured here: 58 ppm just plugged in, 51 after a few minutes of use). A later scan changes the correction when it finds it off by 3 ppm or more.
- The log names what a scan found ("the dongle tunes 51 parts per million high") and what was set. A [Dongle Report](Dongle-Report) measures the dongle without the correction and says the same.

## Loudness

- A DAB station plays at the level the broadcaster sends, which is about that of a music track.
- An FM station is brought to the same range. A fixed gain, worked out from the receiver sample rate, puts a fully modulated station 1 dB below full scale. Nothing is compressed or levelled over time; quiet and loud passages stay as broadcast.

FM, DAB and your own music therefore need about the same volume setting.

### Taking FM or DAB down

How loud "about the same" is depends on what else you play: broadcasters run FM and DAB at a high level, and web radio or quietly mastered music can sit well below it. **FM Level** and **DAB Level** in the settings take a band down by 1 to 12 dB. At 0 dB, the default, nothing is changed. There is no setting above 0: both bands already arrive just below full scale, and anything more would be cut off.

A lower FM Level also gives room to a station that modulates more than the standard allows, whose loudest passages would otherwise be cut off at full scale. Whether that happened is in the log: when a station ends, a line says that its sound "stayed below full scale" or how many samples were "cut off at full scale".

A new level applies from the next station played.

## FM receiver options

| Setting | What it does |
| --- | --- |
| FM Sample Rate | 171 kHz is best for RDS. 200, 240 and 300 kHz give a little more audio bandwidth; RDS becomes less reliable. The rate is also how wide the receiver listens: half of it either side of the station. A weak station close to a strong one is received better at 171 kHz, which keeps more of the neighbour out (measured on one such station: its pilot 12 dB above the noise at 171 kHz, 5 dB at 240 kHz). |
| FM Oversampling | Reduces distortion on strong signals at 171 kHz. It asks the dongle for sixteen times the receiver rate, which a dongle can deliver at 171 kHz only; at the higher rates the setting is ignored. |
| FM De-emphasis | Broadcasts are sent with the treble raised and received with it lowered again by the same curve: 50 µs in Europe, Asia and Australia, 75 µs in the Americas. Each region applies its own, and *FM Radio Region > FM De-emphasis* sets another where a country differs from its region (50 µs, 75 µs or off). It is applied to the sound after the receiver (within 0.1 dB of the curve up to 15 kHz), so RDS and the reception level work on the signal as broadcast. |
