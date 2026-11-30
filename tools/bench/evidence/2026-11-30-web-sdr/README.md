# Web SDR example, 2026-11-30

Not a bench run: `docs/examples/receiver-web-sdr/receiver.json` run live against GB7RDG's 13:00, 14:00 and 15:00 UTC slots, on M0LTE's monitoring machine (CT 150), with pdn-mailcast-receiver 0.43.0 unpacked beside the installed 0.42.0.

- `ex-m9psy.log`: the example on M9PSY's UberSDR, as `receiver-m9psy-as-run.json` (web port 8139, page on this machine only, own state folder; everything else as the example).
- `ex-reading.log`: the same with `audio` changed to M0LTE's Reading UberSDR, as `receiver-reading-as-run.json`, from the 15:00 slot.
- `existing-m9psy.log`: the receiver that was already on that machine, on the same M9PSY UberSDR, cut to its audio, tone, slot, directory, bulletin and channel lines.
- `gb7rdg-headend-done-lines.txt`: what GB7RDG's head end says it sent in each of those slots.
