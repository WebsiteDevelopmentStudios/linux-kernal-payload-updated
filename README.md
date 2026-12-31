# PS4 Linux Payload Updated

A research and build workspace for a PS4 Slim Linux boot chain and CachyOS-based gaming userspace.

## Target

- Console: PlayStation 4 Slim (exact CUH revision still needs to be recorded and validated)
- Firmware: 14.05 with GoldHEN
- Linux userspace: CachyOS/Arch-compatible userspace
- Initial gaming target: Minecraft Java Edition, aiming for stable 50+ FPS and investigating whether 100 FPS is achievable

## Compatibility status

**Firmware 14.05 is not yet verified.** Existing public PS4 Linux payload collections commonly target older firmware ranges. Do not assume an older payload, kernel, exploit offset, or hardware configuration will work on 14.05.

No payload in this repository is currently bootable. This repository starts as a research and reproducible-build workspace.

## Architecture

The project separates these pieces:

1. **Entry point / loader** — a firmware-compatible way to enter the Linux boot path. This must be researched and verified for 14.05.
2. **PS4 kernel** — Linux kernel source plus the required PS4 platform, southbridge, graphics, and device patches.
3. **Initramfs and boot payload** — matched to the exact kernel build and console hardware.
4. **CachyOS-compatible root filesystem** — Arch-based userspace, packages, graphics stack, and desktop.
5. **Gaming profile** — Minecraft Java, performance mods, graphics configuration, and repeatable FPS/frame-time tests.

A standard PC CachyOS ISO is not expected to boot directly on PS4 hardware.

## Safety and validation

- Never flash or overwrite console storage as an early test.
- Keep the existing console setup and recovery path intact.
- Record exact console model, firmware, GoldHEN version, and hardware identifiers before selecting a payload.
- Verify source provenance, patch compatibility, checksums, and build outputs.
- Treat FPS numbers as test results, not guarantees. Performance depends on the PS4's Jaguar CPU, Radeon GPU, memory, cooling, game version, resolution, and settings.

## Build milestones

- [ ] Record console model and software versions.
- [ ] Identify a credible PS4 Linux kernel/patch baseline.
- [ ] Establish whether the 14.05 Linux entry path and required offsets are available.
- [ ] Build a reproducible cross-compilation environment.
- [ ] Build and validate the kernel and matching initramfs.
- [ ] Build the firmware- and hardware-matched payload.
- [ ] Boot from a non-destructive test medium and collect logs.
- [ ] Bring up graphics, audio, networking, and desktop.
- [ ] Benchmark Minecraft at 720p and then 1080p.

## Build host

The build host OS and hardware have not yet been recorded. See the project setup notes before compiling.
