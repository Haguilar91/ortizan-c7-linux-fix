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
4. **It can drop back to 0 later.** Setting it once isn't enough. Switching
   desktop sessions (seen when logging into COSMIC and then GNOME) put the
   hardware volume back to 0 after the one-time fix had already run.

## The fix

| File | Install to | What it does |
|---|---|---|
| `bin/c7-volume-pin` | `~/.local/bin/` | Sets the C7's hardware `PCM` to 100% and unmuted, then **keeps watching it** (`alsactl monitor`) and restores 100% whenever anything changes it. It waits up to 60 s for the card to appear. |
| `systemd/c7-volume-pin.service` | `~/.config/systemd/user/` | Runs the watcher while the C7 is connected: it starts at login **and whenever the C7 is plugged in**, and stops when it's unplugged. |
| `wireplumber/60-ortizan-c7.conf` | `~/.config/wireplumber/wireplumber.conf.d/` | Card: software volume (`api.alsa.soft-mixer`), so PipeWire never touches the broken hardware volume. Output: stable buffering (headroom 8192, period 1024 × 32, quantum 1024, no batch mode) and no suspend or pause when idle. |

With software volume, the C7's hardware stays at 100% (held there by the
watcher) and the desktop slider works normally.

The config is named `60-…` so it loads after any generic `51-*`/`52-*` ALSA
rules you may have (for example a global `api.alsa.headroom = 0`), and its
C7 values win.

### Upgrading from the first version

The first version of this repo had three overlapping files that set
conflicting values (`headroom` 0 vs 8192, `lock-volume` false vs true). They
are merged into `60-ortizan-c7.conf`, which keeps the values that were
actually in effect. Remove the old ones:

```bash
rm -f ~/.config/wireplumber/wireplumber.conf.d/{51-c7-fix,51-c7-speaker,51-usb-fix}.conf
```

## Install

```bash
mkdir -p ~/.local/bin ~/.config/systemd/user ~/.config/wireplumber/wireplumber.conf.d
install -m 755 bin/c7-volume-pin ~/.local/bin/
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

Put the result into the `BindsTo=`, `After=` and second `WantedBy=` lines of
the service. If the card's ID in `/proc/asound/cards` isn't `audio`, add
`Environment=C7_CARD=<id>` to the `[Service]` section.

## Check it works

```bash
amixer -c audio sget PCM                        # should show 4096 [100%]
systemctl --user is-active c7-volume-pin       # active
journalctl --user -u c7-volume-pin -n 5         # "C7 PCM set to 100%"
wpctl status | sed -n '/Sinks:/,/Sources:/p'    # C7 is the default (*) sink
```

To test the watcher, run `amixer -c audio sset PCM 0%`. It should be back
at 100% within a second, and the journal shows "C7 PCM changed to 0/4096,
restoring 100%". Unplugging the C7 stops the service, and plugging it back
in starts it again.

## Uninstall

```bash
systemctl --user disable --now c7-volume-pin.service
rm ~/.config/systemd/user/c7-volume-pin.service ~/.local/bin/c7-volume-pin
rm ~/.config/wireplumber/wireplumber.conf.d/60-ortizan-c7.conf
systemctl --user daemon-reload && systemctl --user restart wireplumber
```
