# Antelope Zen Tour Synergy Core (23e5:a181)

Community notes for [`profiles/zen_tour_sc.json`](../profiles/zen_tour_sc.json).
The profile is the source of truth for offsets and values; this page records how
the evidence was gathered, what was verified from Linux, and practical notes.

**Status:** the profile is a proposal. Every `features` entry is disabled because
the antelope-ctl CLI/WebUI code paths have not been run against this device. The
wire formats marked `linux_verified` were exercised from Linux with a standalone
tool using read → write → verify → restore.

## Hardware summary

- 8 analog inputs. Channel index (byte @17) 0-3 = **Guitar 1-4** (CH1-4,
  Line/Hi-Z), 4-7 = **Preamp 1-4** (CH5-8, Mic/Line, 48V).
- Outputs: Monitor, Headphone 1, Headphone 2 (level/mute buses 0-2), plus Line
  Out 1-8, Reamp, ADAT and S/PDIF as routing destinations.
- 4 virtual mixers, AuraVerb (Gazelle Reverb) on Mixer 1, talkback mic.
- **USB 2.0 Type-B** port: class-compliant UAC2 audio (24 in / 24 out, 24-bit,
  32-192 kHz) plus vendor HID control on interface 3.
- The **USB-C port is Thunderbolt 3** and is not usable from Linux. The front
  panel `MENU → Comms. Interface` setting selects USB or Thunderbolt.

## Evidence sources

1. **macOS USB captures** of the vendor Control Panel (2.0.40, firmware 1.86) on
   hardware owned by the contributor. Each action was performed alone, and its
   command was matched to the 0x73 state change that followed (typically within
   15 ms). Raw captures are not published: they contain the device serial.
2. **The public user manual**, for channel naming, gain ranges and front-panel
   behaviour.
3. **Linux round trips** (see below), which confirmed that the device acts on
   commands sent without the vendor software running.

No vendor software, firmware or binaries were inspected.

### Capturing on macOS (Apple silicon)

When a Windows VM with USB passthrough is not workable, the vendor Control Panel
can run natively on macOS and its HID traffic can be captured on the host:

1. Disable SIP (recoveryOS: `csrutil disable`). **Re-enable it afterwards.**
2. Bring up the USB capture interface after each boot: `sudo ifconfig XHC0 up`
   (`XHC0` is the controller the interface is attached to; check `ifconfig -l`).
3. Capture with `dumpcap -i XHC0`.
4. Each record is a 40-byte Darwin USB header followed by the 320-byte report
   (`frame.len == 360`). Header byte 30 is the endpoint; bytes 36-39 are
   `e5 23 81 a1` (VID/PID, little-endian).

Notes:
- Thunderbolt traffic is not visible on `XHC0`, so connect the interface by USB.
- Over remote desktop, a slow and deliberate UI is needed: hover, wait about 2 s,
  then click. Drag-and-drop routing could not be done remotely.

## Protocol summary

Frames are 320 bytes, magic `0x70` @0, opcode @4, parameter @16.

| What | Opcode | Bytes | Verified from Linux |
|---|---|---|---|
| Input mode | 0x13 | @16=0x4f @17=ch @18=0 Mic / 1 Line / 2 Hi-Z | yes |
| Gain | 0x13 | @16=0x50 @17=ch @18=int8 dB | yes |
| 48V | 0x13 | @16=0x51 @17=ch 4-7 @18=0/1 | yes |
| Phase | 0x13 | @16=0x52 @17=ch @18=0/1 | yes |
| Output level | 0x13 | @16=0x47 @17=bus @18=dB attenuation | yes |
| Output mute | 0x13 | @16=0x48 @17=bus @18=0/1 | yes |
| Dim / Mono | 0x13 | @16=0x68 / 0x69 @17=bus | no (no readback found) |
| Sample rate | 0x12 | @16=0x03 @17=index 0-6 | yes (48 kHz) |
| Clock source | 0x12 | @16=0x04 @17=0 Internal / 1 USB | yes |
| Talkback | 0x12 | @16=0x1f momentary, @16=0x20 level | no |
| Link | 0x14 | @16=0xa2 @17=space @18=pair @19=on | no |
| Mixer strip | 0x17 | @16=0xd4 @17=0x05 @18=mix @19=strip (0=master) @20=fader @21=pan\|mute\|solo @22=send | yes |
| AuraVerb | 0x1d | @16=0xda @17=0x0b, whole parameter set @19-@28 | no |
| Routing | 0x53 | @16=0xd3 @17=0x41 @18=destination, (bank, index) pairs from @19 | yes (Headphone 2) |

Differences from the Zen Go profile: the mixer strip command is opcode 0x17 /
subcmd 0x05 with a send byte, dim is 0x68, and the routing source banks are
numbered differently (computer playback = 0x02, none = 0x0a).

Mixer and routing writes carry the full state for a strip or destination. Read it
first (readback category 0x04 / 0x03), change one field, and write it back.

### 48V has no device-side interlock

The vendor UI needs a modifier-click and Mic mode before it sends 48V, but the
device accepts the 0x51 command directly. Tools must check Mic mode themselves and
ask for confirmation.

### Readback safety

Readback indices outside those the vendor app queries can crash the MCU
(BusFault, power cycle needed). The profile's `category_counts` and `layouts`
limit queries to:

- category 0x00 and 0x01: index 0 (0x01 contains the serial)
- 0x03: indices 0-12
- 0x04: indices 0-3
- 0x0a: index 0
- 0x0b: indices 0, 3 and 4
- 0x11: indices 0-1
- 0x15 and 0x16: index 0
- 0x19: indices 0-31

## Linux audio

- Driver: `snd-usb-audio`. No quirk is needed for DAW use.
- **Verified with REAPER** (ALSA backend, `hw:ZenTourSC`, 24/24 channels, 48 kHz,
  24-bit, block 1024, 3 periods): recording, playback, back-to-back takes, and
  closing/reopening the app.
- Recording channels follow the device's **Computer Record** routing. With the routing used in testing,
  Guitar 1 arrived on capture channel 1 via AFX In/Out.
- **Known issue:** a capture-only stream (no playback stream open) fails with
  `EIO` after the first stream since connect. It works while a playback stream is
  running, so full-duplex DAWs are unaffected. Apps that open capture alone, such
  as Audacity, are unreliable for recording. `quirk_flags=force_iface_reset` did
  not help (kernel 7.0). The `always_set_rate` flag is not available there.
- If the device is at a different rate than requested when the first stream
  opens (USB clock), xHCI logs buffer overruns and the stream fails. Reconnecting
  the device at the target rate recovers it.
- Snap packages of DAWs may expose only a PulseAudio backend. A native install
  with ALSA access was needed.

## Front-panel notes

- Input type (Mic/Line/Hi-Z) cannot be changed from the touchscreen; the
  Control Panel (or this protocol) is required.
- Avoid `MENU → screen calibration`: it left the screen black and stopped the HID
  stream until a power cycle.
- Front-panel encoder changes (gain, levels) appear in the 0x73 state report.

## Open questions

See `open_questions` in the profile.
