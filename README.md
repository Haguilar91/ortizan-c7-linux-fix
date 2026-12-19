# Ortizan C7 USB DAC on Linux (PipeWire / WirePlumber)

Fixes for the **Ortizan C7** USB audio adapter on Linux. It shows up as
**SZONE C7 usb audio** (USB ID `1236:17b8`). Without these fixes it often
plays nothing at all, even though GNOME's volume slider looks normal.

Tested on CachyOS (Arch) with GNOME 51, PipeWire 1.6 and WirePlumber 0.5+.

## The problems

1. **Hardware volume comes up at 0%.** The C7 has its own `PCM` mixer
   control, separate from the desktop volume slider. After a power cycle,
   replug or boot it can sit at `0%`, which is silent whatever the
   desktop slider says.
2. **Wrong volume scale.** The C7 reports a range of 0 to +16 dB for its
   `PCM` control (`amixer -c audio sget PCM` shows `0 [0%] [0.00dB]`).
   PipeWire treats 0 dB as full volume, so if it controls the hardware
   volume it drives it to raw 0, which is silence.
3. **Slow to appear at boot.** Behind a USB hub, the C7 can take more
   than 30 seconds to show up. A one-shot fix that runs at login then
   gives up with `Invalid card number 'audio'`.

## The fix

| File | Install to | What it does |
|---|---|---|
| `systemd/c7-volume-pin.service` | `~/.config/systemd/user/` | Sets the C7's hardware `PCM` to 100% and unmuted. It runs at login **and every time the C7 is plugged in**, and retries for up to 60 s. |
| `wireplumber/51-c7-fix.conf` | `~/.config/wireplumber/wireplumber.conf.d/` | Software volume for the C7 card (`api.alsa.soft-mixer`). PipeWire stops touching the broken hardware volume. Also sets larger buffers and no suspend. |
| `wireplumber/51-c7-speaker.conf` | same | Turns off hardware volume and mute on the C7 output nodes. |
| `wireplumber/51-usb-fix.conf` | same | Node-level tuning for the C7 output: soft mixer, no suspend, fixed quantum, locked volume. |

With software volume, the C7's hardware stays at 100% (set by the service)
and the desktop slider works normally.

> **Note:** `51-c7-fix.conf` and `51-usb-fix.conf` overlap. One sets
> `api.alsa.headroom = 0` and `channelmix.lock-volume = false`, the other
> `8192` and `true`. They are published exactly as they run on the setup
> they were tested on. If you see glitches or crackling, try removing one.

## Install

```bash
mkdir -p ~/.config/systemd/user ~/.config/wireplumber/wireplumber.conf.d
cp systemd/c7-volume-pin.service ~/.config/systemd/user/
cp wireplumber/*.conf ~/.config/wireplumber/wireplumber.conf.d/
systemctl --user daemon-reload
systemctl --user enable --now c7-volume-pin.service
systemctl --user restart wireplumber
```

`enable` hooks the service to both `default.target` (login) and the C7's
device unit
(`dev-snd-by\x2did-usb\x2dSZONE_C7_usb_audio_20240423\x2d00.device`), so
it also runs on replug. systemd may say the device unit is
"non-existent". That's expected, because device units have no unit file.

### If your C7 has a different ID

The device unit name contains the serial (`20240423`). Check yours:

```bash
ls /dev/snd/by-id/
systemd-escape -p --suffix=device /dev/snd/by-id/usb-SZONE_C7_usb_audio_XXXXXXXX-00
```

Put the result into the `After=` and second `WantedBy=` lines of the
service. If `amixer -c audio` doesn't find the card, check its ID in
`/proc/asound/cards` and change `-c audio` to match.

## Check it works

```bash
amixer -c audio sget PCM                        # should show 4096 [100%]
journalctl --user -u c7-volume-pin -n 5         # "Finished Restore Ortizan C7 PCM"
wpctl status | sed -n '/Sinks:/,/Sources:/p'    # C7 is the default (*) sink
```

Unplug and replug the C7. A new "Finished" line should appear in the
journal, and the hardware volume should be back at 100%.

## Uninstall

```bash
systemctl --user disable --now c7-volume-pin.service
rm ~/.config/systemd/user/c7-volume-pin.service
rm ~/.config/wireplumber/wireplumber.conf.d/{51-c7-fix,51-c7-speaker,51-usb-fix}.conf
systemctl --user daemon-reload && systemctl --user restart wireplumber
```
