# XNU for the Xiaomi Mi 6 (sagit): Xcode 16 kernel build

Patches and build scripts that compile Apple's open-source XNU kernel (`xnu-8796.141.3`) for the Snapdragon 835 in the Xiaomi Mi 6. This is a hobby port for a phone its owner boots from RAM. Nothing here flashes a phone.

**This repository builds with Xcode 16.0.** The reference builds of this port use Xcode 15.0, which GitHub's runners no longer have. Everything built here is labelled `XCODE16`: the file names, the report and the kernel's version line. An Xcode 16 kernel counts as untested until it has booted on the phone.

**This branch (`fenced`) is a separate kernel that can write.** With the boot argument `ufsrw=1` it may write to the phone's storage, but only inside the `userdata` partition (patch `0300`). Without it, it only reads, like the kernel of branch `features`, which can't write at all. Kernels from this branch have `FENCED` in their version line. Use it only if you know that `userdata` may be overwritten.

## What is here

| Path | Contents |
|---|---|
| `patches/` | The patch series, the same bytes as in the Xcode 15 builds. `patches.sha256` lists them. |
| `compat-xcode16/` | Build compatibility only. One patch: the `kernelContent` field from Apple's later open-source XNU. |
| `scripts/` | Fetch and patch the sources, check them, keep KDK downloads out, list errors, pack the kernel. |
| `expected-source.sha256` | Hashes of the most important source files after patching. The build stops if one differs. |
| `.github/workflows/xnu-xcode16.yml` | The build. It only starts by hand (Actions, Run workflow). |

## What is not here

No iOS files, no IPSW, no Xcode, no Kernel Debug Kit, no phone firmware and no boot images. The build fetches public source code from GitHub and bearssl.org at fixed commits or release tags, and uses the Xcode that GitHub's runner already has.

**No KDK.** XNU links KDK libraries only for a few Apple machine types, not for this one. `KDKROOT` is an empty folder, the KDK download is cut out of the build script, its download hosts are blocked, and the run fails if a KDK shows up anyway.

**UFS write block and fence.** Patch `0196` makes the kernel refuse every command that could write to the phone's storage. It is unchanged. On this branch, patch `0300` comes after it and replaces the block with a fence: LUN 0, `userdata` from the partition table, checked against fixed values, and nothing else. Query, task management, unmap and format requests don't exist in the driver and are refused by the check before the doorbell.

**RAM layer (patch `0198`, off by default).** With `ufsram=MiB` the kernel keeps writes to its root disk in RAM, so a read-write system can run without a single write to the phone. They are gone after a reset. The write block stays as it is.

**Temperatures and input (patches `0199` and `0200`, off by default).** `sagit_tsens=N` prints the chip's temperature sensors, `sagit_throttle=T` lets the scheduler use fewer cores when the chip is hot, and `sagit_input=1` uses the Mi 6 wiring for keys and touch. Clocks, regulators, the PMIC and the charger are never changed.

**RAM layer and display (patches `0201` and `0202`).** `0201` gives blocks of the `ufsram` layer back when HFS frees them, so deleted files no longer fill it. It touches RAM only, the write block of patch `0196` is unchanged. `0202` shows the iPhone 8 display (750x1334) scaled to the whole 32 bpp panel when the device tree describes an iPhone 8. `sweetfb_native=1` turns that off.

**Power (patches `0217` and `0218`, off by default).** `sagit_power=N` switches off and restarts through PSCI, shows the battery when the charger started the phone, and shuts down at a low battery. It only reads the PMIC.

## Result

The run's `sagit-XCODE16-kernel` artifact holds `kernel.development.sweet.XCODE16`, the build log, the list of source hashes, a report and `SHA256SUMS`. If the build fails, the run page lists each different compiler error once.

## Licences

See [LICENSES.md](LICENSES.md).
