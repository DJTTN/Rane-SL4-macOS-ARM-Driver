# DJTTN experimental contribution — v1.5.0.1-TTN-r2

Thank you to **pepelee (PPLEE)**, **Ben XO**, and all contributors for their work keeping the Rane SL 4 useful on modern Macs. This is a small independent contribution, not a replacement for the upstream project or an official release. The original copyright notices, attribution, history and [GPL-3.0-or-later license](LICENSE) remain intact; DJTTN's changes are offered under the same license.

Upstream: https://github.com/pepeleedj/Rane-SL4-macOS-ARM-Driver  
Discussion: https://github.com/pepeleedj/Rane-SL4-macOS-ARM-Driver/issues/28  
Base: upstream v1.5.0, commit `759ead0548a5d6cf0dbf6d44c68c25d17a2d25a3`. Modified December 25–26, 2026 JST.

## Changes for review

- Check USB configuration, HID endpoint availability, initial stall clears, buffer allocation and first read enqueue; roll back incomplete opens and ignore stale completions while retaining the existing retry path.
- Check playback and capture alternate setting 1 independently and release unsuccessful audio resources without discarding healthy HID state.
- Bound retries when bcdDevice is unreadable; distinguish audio and firmware modes and avoid publishing unknown modes.
- Distinguish invalid or unanswered test-kit prompts from explicit negative responses; add fault fixtures and fix Bash 3.2 fixture extraction.
- Document the failure paths. No deliberate changes to the audio engine, DSP, clock, sample-rate guard delay, firmware or Serato API.

`SL4-upstream-review-r2.patch` is the focused five-file review patch. On a clean checkout of the exact base commit, run `git apply --check SL4-upstream-review-r2.patch` before applying it. If the changes are already present, do not apply the patch again. The local test build used an additional test-version label; the upstream patch intentionally omits that branding.

## Limited hardware and build observations

M5 Mac, macOS 26.7.1, SL 4 firmware 1.02, externally powered via a high-speed USB 2 hub, DJM-400, SL-1200 MK3, Serato DJ Pro 2.5.5. HAL replacement only; upstream v1.5.0 API retained.

- Native arm64/x86_64 release/debug builds passed. Stand-in checks: USB faults 111/111, audio mix 8/8, kit fixtures 63/63, changeover 8/8.
- Ten-second silent I/O test passed; scratching at 48 kHz was satisfactory to the DJ, with zero reported input dropouts during the observed run.
- 48→96→48 kHz resumed streaming, with a brief audible interruption; recorded driver detection-to-restart intervals 1.227 and 1.235 seconds.
- PHONO→CD→PHONO continued streaming; subsequent scratching was satisfactory.
- USB A replug and A→B/B→A recovered after recognition (0.720, 0.767, 0.686 seconds respectively). B→A first exclusive open was refused, then retried successfully. These observations do not establish that the patch alone caused recovery.

The intervals are driver-log timing, not physical audio latency or measured audible silence. Counters may reset on reconnect. Long-duration operation, other systems, two-Mac changeover, sleep/wake, physical latency, and a complete r2 Test-Kit remain unverified. No claim is made of universal compatibility or a fix for the previous disconnection.

## Distribution

Source review only. This fork does not provide a universal installation package for the experimental changes. For normal use, please refer to the upstream project and its official releases. No unsigned local installer, raw diagnostic logs, private files or music are published here. The upstream maintainers are welcome to review or adapt the changes, and their guidance is appreciated.

— DJTTN
