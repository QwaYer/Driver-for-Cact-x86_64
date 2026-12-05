# 🧩 Driver-for-Cact

<p align="center">
  <img src="https://img.shields.io/badge/version-3.0.0-green.svg?style=for-the-badge" alt="Version: 3.0.0">
  <img src="https://img.shields.io/badge/license-GPLv3-blue.svg?style=for-the-badge" alt="License: GPLv3">
  <img src="https://img.shields.io/badge/arch-x86_64-red.svg?style=for-the-badge" alt="Arch: x86_64">
  <img src="https://img.shields.io/badge/format-cctk-green.svg?style=for-the-badge" alt="Output: *.cctk">
</p>

<p align="center">
  All CactOS <strong>non-network</strong> kernel drivers in one place — the
  out-of-tree modules (<code>.cctk</code>) packed into one
  <strong><code>drvrepo.tar.zst</code></strong> archive.
</p>

---

## 📦 Drivers

| Driver | Module | Kind |
|---|---|---|
| [`AHCI-for-Cact-x86_64`](../AHCI-for-Cact-x86_64) | `ahci.cctk` | PCI storage |
| [`NVMe-for-Cact-x86_64`](../NVMe-for-Cact-x86_64) | `nvme.cctk` | PCI storage |
| [`Intel-HDA-for-Cact-x86_64`](../Intel-HDA-for-Cact-x86_64) | `hda_audio.cctk` | PCI audio |
| [`Intel-GPU-for-Cact-x86_64`](../Intel-GPU-for-Cact-x86_64) | `i915.cctk` | PCI display |
| [`Virtio-gpu-for-Cact-x86_64`](../Virtio-gpu-for-Cact-x86_64) | `virtio_gpu.cctk` | virtio display |
| [`EXT4-for-Cact-x86_64`](../EXT4-for-Cact-x86_64) | `ext4.cctk` | filesystem |
| [`FAT32-for-Cact-x86_64`](../FAT32-for-Cact-x86_64) | `fat32.cctk` | filesystem |
| [`USB-storage-for-Cact-x86_64`](../USB-storage-for-Cact-x86_64) | `usb_storage.cctk` | USB storage |

The network modules (`virtio_net`, `yukon`, `rt2800usb`) deliberately do not
live here: they travel in their own `netdrvrepo` module
([`Network-for-Cact-x86_64`](https://github.com/QwaYer/Network-for-Cact-x86_64)).

The list lives in [`drivers.list`](drivers.list) — one sibling repository name
per line (the `-for-Cact-x86_64` suffix is implied) — and drives this
repository's own build.

This repository owns no driver sources: every driver stays its own Meson project
in its own repository, and this aggregator only builds them together and packs
the result.

## 🔨 Building

Build every driver and pack the signed modules into `drvrepo.tar.zst`:

```sh
meson setup build-meson
ninja -C build-meson drvrepo
ninja -C build-meson distclean
```

Override the kernel tree (for `tools/cact_sign.py`) if needed:

```sh
meson configure build-meson -Dkern_root=/path/to/CactKernel-x86_64
```

The archive is built at the repository root and is a build product (gitignored).
It has the same ustar + zstd shape as `firmrepo.tar.zst`, with every module
under `usr/lib/modules/`, so the boot loader hands it over as one Multiboot2
module. The kernel streams a single member out of `/dev/drvrepo` when a module is
asked for — a bare name is enough (`modload ahci.cctk`), no extraction to disk
needed. To extract by hand, pipe the node in (the zstd CLI refuses a character
device as a named input): `cat /dev/drvrepo | zstd -dc | tar -x - usr/lib/modules/<mod>.cctk`.

## 🗂️ Layout

```
Driver-for-Cact-x86_64/
├── drivers.list          ← sibling repositories to bundle
├── meson.build           ← builds every driver in drivers.list
├── meson_options.txt     ← -Dkern_root (tools/cact_sign.py)
└── drvrepo.tar.zst       ← build product: usr/lib/modules/*.cctk
```

Each `.cctk` is a single relocatable object (`ET_REL`, `-mcmodel=kernel`) that
the kernel's module loader maps and relocates — compiled straight to that file
instead of being archived.

## 🔗 Ecosystem

| Piece | Role |
|-------|------|
| **[CactOS-x86_64](https://github.com/QwaYer/CactOS-x86_64)** | Workspace integrator — drives the whole chain |
| **[CactBridge-x86_64](https://github.com/QwaYer/CactBridge-x86_64)** | ISO packager — ships `drvrepo.tar.zst` as the `drvrepo` module |
| **[CactKernel-x86_64](https://github.com/QwaYer/CactKernel-x86_64)** | Parses the `drvrepo` module, serves `/dev/drvrepo`, loads the `.cctk` |
| **[Network-for-Cact-x86_64](https://github.com/QwaYer/Network-for-Cact-x86_64)** | The network counterpart — packs the network modules into `netdrvrepo` |
