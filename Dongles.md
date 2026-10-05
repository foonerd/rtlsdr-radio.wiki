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

On DAB the dongles did not differ: the ensembles measured were received alike by all seven, and DAB stations played on each.

All of them were used with the PPM correction at 0.

Two dongles with an E4000 tuner, the Nooelec NESDR SMArt XTR and the NESDR XTR+, have played FM and DAB stations with the plugin without a fault. They have not been measured side by side with the others yet. The other tuners RTL-SDR dongles are built with (FC0012, FC0013) are driven by the same library, and the plugin takes whatever gain steps a tuner offers, but they have not been tried.

## How the plugin tells dongles apart

A gain measured for an FM station belongs to the dongle it was measured with. The plugin recognises a dongle by what it reports over USB (its name, serial number and the port it is in) and measures again when that changes. Many generic sticks report the same name and the same serial number; two of those in the same port look like one dongle, and the kept gains are then used for up to a week.

## Practical points

- **Use a short USB extension cable.** It lets the dongle sit away from the player, whose own electronics are a source of radio noise, and frees the neighbouring ports. A poor cable causes drop-outs and failed starts; use a good one and keep it short.
- **One dongle at a time.** The plugin uses the first RTL-SDR dongle it finds.
- **A dongle that stops delivering.** If the plugin reports that the dongle is not delivering a signal, unplug it and plug it in again. See [Troubleshooting](Troubleshooting#the-dongle-is-not-delivering-a-signal).
- **Heat.** These dongles run warm; that is normal. The crystal drifts a little as it warms, which the plugin follows.
