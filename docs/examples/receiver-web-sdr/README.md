# Receiver on a web SDR, with no radio

The simplest receiver: no radio, no sound card. It listens through a public [UberSDR](https://ubersdr.org/) receiver over the internet, and tunes it itself for each slot.

| File | Goes in |
|---|---|
| [`receiver.json`](receiver.json) | `/etc/pdn-mailcast/receiver.json` |

Change two things:

- `audio`: `ubersdr:` and the address of an UberSDR that hears GB7RDG on 40 m. The one here is M9PSY's in Dalgety Bay, Fife, about 530 km from GB7RDG. You can also paste the address you would open in a browser, such as `ubersdr:https://m9psy.tunnel.ubersdr.org/`.
- `bbs`: your BBS's login for the receiver.

Leave out `dialKHz`: the receiver works it out, and the next section says what it picks.

## What it tunes, and why it fits

| | |
|---|---|
| Centre of GB7RDG's signal | 7.053800 MHz |
| Width of the signal | 3240 Hz: 2400 baud with roll-off 0.35, so 7.052180 to 7.055420 MHz |
| Dial the receiver picks | 7.052000 MHz USB: the centre less 1.8 kHz |
| What it asks the UberSDR for | 48 kHz of raw IQ centred on that dial, 7.028 to 7.076 MHz |
| The filter | Its own, applied to that IQ: USB, 150 to 3450 Hz above the dial, so 7.052150 to 7.055450 MHz, 3300 Hz wide |

So the whole signal is inside the filter, with 30 Hz to spare at each edge, and sits at 1800 Hz in the audio, where the modem expects it. The filter and mode you would choose on the UberSDR's own web page play no part: the receiver takes the raw IQ and filters it itself. The IQ request and the filter are fixed in the receiver, from pdn-soundmodem 0.108.0, which pdn-mailcast-receiver 0.43.0 has built in; there is no setting for them. Only the dial can be moved, with `dialKHz`, and there is no reason to.

The receiver only connects from 2 minutes before each slot until the slot is over, at most 12 minutes after it starts, so it holds one of the UberSDR's listener places for no longer than it needs. Once it has heard GB7RDG's directory it also follows the other stations and evening slots that directory lists: in the test below the 8 slots a day became 20, GM8BPQ's at half past included.

## Check it

The journal at start-up (lines shortened):

```
pdn-mailcast receiver 0.43.0: listening on ubersdr:m9psy.tunnel.ubersdr.org (USB dial 7.052 MHz), delivering to LinBPQ at 127.0.0.1:8011 as Q0CAST
audio: on 2026-11-30 the web SDR listens to all 8 daylight slots, at 09:00, 10:00, 11:00, 12:00, 13:00, 14:00, 15:00 and 16:00 UTC, from 2 minutes before each to 12 after
```

And when a slot opens:

```
audio: web receiver m9psy.tunnel.ubersdr.org, USB dial 7.052 MHz, signal centre 7.0538 MHz (M9PSY, RX888 with end-fed long wire (GPSDO), Dalgety Bay, Scotland, UK, reference offset 0 Hz)
```

A tone close to 1800 Hz in the slot's `tone:` line means the dial is right. An UberSDR with no GPS reference can be some tens of Hz out: the Reading one below read 1843.8 Hz, and still decoded everything. How strong it is depends on the path to that UberSDR.

## What was seen

The file as it is here, run on 2026-11-30 against GB7RDG's real slots, beside a receiver that was already running on the same UberSDR, with its own config:

| Slot (UTC) | GB7RDG sent | This file, on M9PSY | Existing receiver, same SDR | This file, on M0LTE's Reading UberSDR |
|---|---|---|---|---|
| 13:00 | 163 frames, 1200 bps | tone -1 dB, 0 frames | tone 1 dB, 0 frames | not running |
| 14:00 | 72 frames, 600 bps, long interleaver | tone -1 dB, 0 frames | tone -1 dB, 0 frames | not running |
| 15:00 | 163 frames, 1200 bps | tone 10 dB, 123 frames, directory heard | tone 10 dB, 123 frames, directory heard | tone 49 dB, all 163 frames, directory heard |

At 13:00 and 14:00 the path to Fife was closed; both receivers heard only the tone, and agreed to within 1.5 dB and 0.1 Hz. At 15:00 it opened, and the two on M9PSY decoded 123 frames each. The copy on the Reading UberSDR (`audio` changed to `ubersdr:http://10.45.0.202:8080/` on the local network) decoded every frame sent. Its tone was 43.8 Hz high, an error of that SDR's own clock, which the modem allowed for.

The two copies ran on M0LTE's monitoring machine, each with the web page on another port and on that machine only, and its own state folder. They were the released pdn-mailcast-receiver 0.43.0; the receiver already there was 0.42.0, which has the same pdn-soundmodem 0.108.0 built in. Their logs are in [`tools/bench/evidence/2026-11-30-web-sdr`](../../../tools/bench/evidence/2026-11-30-web-sdr/).

## Not tested here

Other public UberSDRs; delivery to a BBS (the test had none, so bulletins were completed and kept waiting); evening slots. The filter edges are from the receiver's code at the version it ships with, not measured on live audio.
