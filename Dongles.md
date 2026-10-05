# Dongles

The plugin works with RTL-SDR USB dongles: receivers built around the RTL2832U chip with a separate tuner chip. They are sold for a few pounds or euros as "DVB-T sticks" and for somewhat more as purpose-made software radio receivers.

## What to buy

Any dongle with an **R820T, R820T2 or R828D tuner** will do. The difference between a cheap one and a good one is mostly the crystal (how exactly it is tuned), the shielding and the connector.

- **Purpose-made receivers** (RTL-SDR Blog V3 and V4, Nooelec NESDR SMArt and similar) have a temperature-compensated crystal that is within 1 or 2 ppm, a metal case and an SMA antenna connector. They are the trouble-free choice.
- **Cheap generic sticks** work for FM and DAB. Their crystals are typically 15 to 60 ppm off; the plugin measures and follows that by itself (see [Gain, Frequency and Loudness](Gain-Frequency-and-Loudness#frequency-correction-ppm)). They usually have a small MCX antenna socket and come with an antenna too short for the FM band.
- A dongle with a **bias tee** (the RTL-SDR Blog models, Nooelec SMArTee) can power an active antenna through the cable.
- Dongles with an **E4000 tuner** (the Nooelec "XTR" models, made for an extended tuning range) play FM and DAB too.

## Dongles measured with the plugin

The following were measured one after another on one player with one antenna, with the plugin's own survey; the player, the site and the method are described under [Test Setup](Test-Setup). "FM stations" is the number found by an FM scan at the Balanced sensitivity. The figures show how the dongles compare, not what you will receive at your location.

| Dongle | Tuner | Crystal error | FM stations found | Remarks |
| --- | --- | --- | --- | --- |
| RTL-SDR Blog V3 | R820T | about 1 ppm | 27 | |
| Nooelec NESDR SMArt v5 | R820T | about 1 ppm | 28 | |
| RTL-SDR Blog V4 | R828D | about 1 ppm | 23 | FM reception a little weaker than the R820T dongles on the same antenna (stereo pilots 2 to 7 dB lower), with either driver |
| Generic stick, R820T | R820T | about 1 ppm | 28 | one unit stopped delivering samples after many starts in a row, until it was replugged |
| Generic blue stick | R820T | 14 ppm | 27 | |
| Generic blue stick | R820T | 51 ppm | 28 | |
| Generic black stick | R820T | 51 ppm | 28 | |
| Nooelec NESDR SMArt XTR v5 | E4000 | under 1 ppm | 28 | 14 gain steps, the top ones 5 and 8 dB apart. Repeats every station about 24 dB weaker at a mirror place (see below) |
| Nooelec NESDR XTR+ | E4000 | under 1 ppm | 27, and 2 that are not stations | As the SMArt XTR, the mirror copy about 22 dB down; the scan listed two such copies as stations (see below). Names itself as a generic "RTL2838UHIDIR" |

On DAB the dongles did not differ much: the ensembles measured were received alike by the seven R820T and R828D dongles and at least as well by the two E4000 ones, and DAB stations played on each.

All of them were used with the PPM correction at 0.

### The E4000's mirror

An E4000 tuner brings the band straight down to zero frequency, and what it delivers contains every station twice: where it is, and 22 to 24 dB weaker at the same distance on the other side of the frequency the tuner is set to. The R820T dongles measured here keep such a copy 50 to 60 dB down. Most of the time this goes unnoticed, since a copy that much weaker is covered by whatever station it lands on. It shows in two ways:

- **A station is measured weaker than it is.** On the test site one station arrives about 37 dB above the others. During the scan its copy landed on another station, which was measured 9 to 14 dB weaker than with the other dongles. It was still found.
- **A copy is listed as a station.** With the NESDR XTR+ the scan at the Balanced setting listed two stations that are not on the air, at the mirror places of two strong stations where the band happens to be empty. Such an entry carries the strong station's stereo pilot, so the scan takes it for a station. It is recognised by where it sits (as far from the middle of the scan's 2 MHz slice as a strong station on the other side) and by not being a station when played. Delete the entry in the Station Manager. The SMArt XTR listed none at Balanced and Sensitive.

DAB is not affected: both E4000 dongles received the ensembles measured at least as well as the others.

The other tuners RTL-SDR dongles are built with (FC0012, FC0013) are driven by the same library, and the plugin takes whatever gain steps a tuner offers, but they have not been tried.

## A dongle that is not in the table

Make a [dongle report](Dongle-Report) with it and send it to the project through the [community thread](https://community.volumio.com/t/plugin-fm-dab-radio-rtl-sdr/74311). It holds what the table above was made from.

## How the plugin tells dongles apart

A gain measured for an FM station belongs to the dongle it was measured with. The plugin recognises a dongle by what it reports over USB (its name, serial number and the port it is in) and measures again when that changes. Many generic sticks report the same name and the same serial number; two of those in the same port look like one dongle, and the kept gains are then used for up to a week.

## Practical points

- **Use a short USB extension cable.** It lets the dongle sit away from the player, whose own electronics are a source of radio noise, and frees the neighbouring ports. A poor cable causes drop-outs and failed starts; use a good one and keep it short.
- **One dongle at a time.** The plugin uses the first RTL-SDR dongle it finds.
- **A dongle that stops delivering.** If the plugin reports that the dongle is not delivering a signal, unplug it and plug it in again. See [Troubleshooting](Troubleshooting#the-dongle-is-not-delivering-a-signal).
- **Heat.** These dongles run warm; that is normal. The crystal drifts a little as it warms, which the plugin follows.
