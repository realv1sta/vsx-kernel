# VSX Linux kernel

**VSX** is a lean, laptop-focused Linux kernel built from **vanilla Linux 7.3.8**
with a committed `.config` tuned for low memory use without giving up daily
desktop usability.

This repository contains the complete upstream kernel source tree plus the
exact configuration used to build the VSX kernel. There are **no out-of-tree
patches** — every behavioural difference comes from the committed `.config`
and the release string.

> This repository was previously `visnux-kernel`. It has been rebranded to
> **`vsx-kernel`** and updated from the old Visnux 7.2.15 tree to Linux 7.3.8.
> The previous source, `.config`, and documentation remain available in this
> repository's git history.

---

## Kernel identity

| Property | Value |
|---|---|
| Kernel version | `7.3.8` |
| Release string | `7.3.8-vsx` |
| Source | vanilla `linux-7.3.8` from <https://kernel.org> |
| Architecture | `x86_64` |
| Configuration | [`.config`](.config) |
| Local version | `CONFIG_LOCALVERSION="-vsx"` |
| `LOCALVERSION_AUTO` | disabled, for a stable `7.3.8-vsx` release string |
| Module compression | ZSTD (`.ko.zst`) |
| Licence | GPL-2.0-only (see [`COPYING`](COPYING)) |
| Packages | `vsx-kernel` / `vsx-kernel-headers` `7.3.8-1` |
| Package repo | [ELOV](https://github.com/realv1sta/ELOV) |

---

## Design goals

1. **Small resident footprint.** Large or optional drivers are built as
   modules, debug options are trimmed, and unused hardware support is removed.
2. **Still a normal desktop kernel.** Graphics, Wi-Fi, touchpad, audio,
   Bluetooth, suspend/resume, KVM, and modern sandboxing all remain usable.
3. **Predictable releases.** The release string is fixed at `7.3.8-vsx`, with no
   `-g<commit>` suffix, so boot entries and module paths do not move under you.
4. **Auditable tree.** Vanilla upstream source, one committed configuration.

This is a personal laptop kernel, not a general-purpose distribution kernel.
See [Known trade-offs](#known-trade-offs) for what is intentionally absent.

---

## Target hardware

The configuration was tuned and validated on an ASUS laptop with:

| Component | Hardware |
|---|---|
| CPU | AMD Ryzen 5 3500U (4 cores / 8 threads, Picasso/Raven) |
| GPU | AMD Radeon Vega integrated graphics (`1002:15d8`) |
| Wi-Fi | Realtek RTL8821CE (`10ec:c821`) |
| Touchpad | ELAN1200 on DesignWare I²C (`AMDI0010`) |
| Audio | Realtek ALC256 + HDMI/DisplayPort audio |
| Storage | NVMe SSD, ext4 root |
| Firmware | zstd-compressed firmware under `/lib/firmware` |

The kernel still includes a broad set of modules and should boot on most
x86_64 machines, but the lean choices are aimed at this class of laptop.

---

## Configuration highlights

### Graphics

| Option | Value | Why |
|---|---|---|
| `CONFIG_DRM_AMDGPU` | `m` | Vega/Picasso graphics |
| `CONFIG_DRM_AMD_DC` | `y` | Display Core |
| `CONFIG_DRM_FBDEV_EMULATION` | `y` | Kernel console on the GPU |
| `CONFIG_DRM_SIMPLEDRM` | `y` | Early EFI framebuffer console |
| `CONFIG_SYSFB_SIMPLEFB` | `y` | Simple framebuffer support |
| `CONFIG_DRM_I915` | `n` | No Intel GPU |
| `CONFIG_DRM_VIRTIO_GPU` | `n` | No virtio GPU |
| `CONFIG_AGP` | `n` | Not needed |

### Networking

| Option | Value |
|---|---|
| `CONFIG_RTW88` / `CONFIG_RTW88_8821CE` | `m` |
| `CONFIG_BT`, `CONFIG_BT_HCIBTUSB`, `CONFIG_BT_RTL` | `m` |
| `CONFIG_FW_LOADER_COMPRESS_ZSTD` | `y` |

### Input, audio, platform

| Option | Value |
|---|---|
| `CONFIG_I2C_DESIGNWARE_PLATFORM` | `m` |
| `CONFIG_I2C_HID_ACPI`, `CONFIG_HID_MULTITOUCH` | `m` |
| `CONFIG_PINCTRL_AMD` | `y` |
| `CONFIG_SND_HDA_CODEC_REALTEK` | `m` |
| `CONFIG_SND_HDA_CODEC_HDMI` | `m` |
| `CONFIG_ASUS_WMI`, `CONFIG_ASUS_NB_WMI` | `m` |
| `CONFIG_SENSORS_K10TEMP` | `m` |
| `CONFIG_SP5100_TCO` | `m` |

### Power and scheduling

| Option | Value |
|---|---|
| `CONFIG_CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` | `y` |
| `CONFIG_X86_AMD_PSTATE` | `y` |
| `CONFIG_HZ` | `250` |
| `CONFIG_NR_CPUS` | `8` |
| `CONFIG_NUMA` | `n` |
| `CONFIG_HIBERNATION` | `n` |

The default governor is **schedutil**, not `userspace`. `amd_pstate=active` is
used on the boot command line.

### Usability and security

| Option | Value | Why |
|---|---|---|
| `CONFIG_USER_NS` | `y` | Flatpak, bwrap, Chromium sandboxes |
| `CONFIG_BPF_SYSCALL` | `y` | Modern BPF tooling |
| `CONFIG_CGROUP_BPF` | `y` | BPF cgroup hooks |
| `CONFIG_RANDOMIZE_BASE` | `y` | KASLR |
| `CONFIG_CPU_MITIGATIONS` | `y` | CPU mitigations enabled |
| `CONFIG_MODULE_SIG` | `n` | Unsigned local modules load normally |
| `CONFIG_SECURITY_LOCKDOWN_LSM` | `n` | No lockdown LSM |

### Memory and storage

| Option | Value |
|---|---|
| `CONFIG_ZRAM` | `m` |
| `CONFIG_ZRAM_BACKEND_ZSTD` | `y` |
| `CONFIG_ZRAM_DEF_COMP_ZSTD` | `y` |
| `CONFIG_MODULE_COMPRESS_ZSTD` | `y` |
| `CONFIG_EXT4_FS` | `y` |
| `CONFIG_BLK_DEV_NVME` | `m` |
| `CONFIG_BTRFS_FS`, `CONFIG_XFS_FS`, `CONFIG_FUSE_FS`, `CONFIG_OVERLAY_FS` | `m` |

Zram is built as a module and defaults to zstd compression, but it is **not**
activated automatically. See [Compressed swap with zram](#compressed-swap-with-zram).

### Trimmed for size

- `CONFIG_SLUB_DEBUG` and `CONFIG_DEBUG_MEMORY_INIT` disabled
- `CONFIG_DEBUG_INFO_NONE=y` (no debug info)
- `CONFIG_DEBUG_DEVRES`, `CONFIG_DEBUG_STACK_USAGE`, `CONFIG_DEBUG_BOOT_PARAMS`,
  `CONFIG_DEBUG_ENTRY`, `CONFIG_X86_DEBUG_FPU` disabled
- `CONFIG_LEGACY_TIOCSTI` disabled
- `CONFIG_NUMA` and `CONFIG_HIBERNATION` disabled
- Intel GPU, virtio GPU, and AGP support removed

---

## Known trade-offs

This configuration is deliberately small. The following are **not** enabled and
should be added if you need them:

- `CONFIG_NF_TABLES` — no nftables; use the legacy firewall path if needed
- `CONFIG_WIREGUARD` — no in-kernel WireGuard
- `CONFIG_NTFS3_FS` — no NTFS3 driver
- `CONFIG_MEMCG` — no memory cgroup controller
- `CONFIG_PSI` — no pressure-stall information
- `CONFIG_MODULE_SIG` / `CONFIG_SECURITY_LOCKDOWN_LSM` — no signed-module or
  lockdown enforcement; Secure Boot must stay disabled for this kernel
- `CONFIG_HIBERNATION` — suspend works, hibernation does not

Everything else needed for a normal desktop — GPU, Wi-Fi, Bluetooth, touchpad,
audio, USB, NVMe/SATA, ext4, KVM, and namespaces — is present.

---

## Repository layout

| Path | Purpose |
|---|---|
| `arch/`, `block/`, `crypto/`, `drivers/`, `fs/`, `include/`, `kernel/`, `lib/`, `mm/`, `net/`, `security/`, `sound/`, `virt/` | Vanilla Linux 7.3.8 source |
| [`.config`](.config) | The committed VSX configuration |
| `Makefile`, `Kbuild`, `Kconfig`, `scripts/` | Kbuild |
| `Documentation/` | Upstream kernel documentation |
| `README.md` | This document |

The old Visnux-specific `docs/` directory was removed together with the 7.2.15
tree. It remains in git history and in the backup taken during the conversion.

---

## Building

### Requirements

A normal kernel build toolchain:

```sh
sudo pacman -S --needed base-devel bc bison flex libelf openssl perl python \
                     kmod cpio zstd tar
```

### Build in-tree

```sh
git clone https://github.com/realv1sta/vsx-kernel.git
cd vsx-kernel

# Honour the committed configuration
make olddefconfig

# Build the kernel image and all modules
make -j"$(nproc)"
```

The resulting image is `arch/x86/boot/bzImage`.

### Install manually

```sh
sudo make INSTALL_MOD_PATH=/usr modules_install

sudo install -m644 arch/x86/boot/bzImage /boot/vmlinuz-7.3.8-vsx
sudo install -m644 System.map          /boot/System.map-7.3.8-vsx
sudo install -m644 .config             /boot/config-7.3.8-vsx
sudo install -m644 arch/x86/boot/bzImage /boot/vmlinuz-vsx

sudo mkinitcpio -p vsx-kernel
```

The `vsx-kernel` preset expects:

| File | Purpose |
|---|---|
| `/boot/vmlinuz-vsx` | Kernel image used by the preset |
| `/boot/initramfs-vsx.img` | Default initramfs |
| `/boot/initramfs-vsx-fallback.img` | Fallback initramfs (`-S autodetect`) |
| `/etc/mkinitcpio.d/vsx-kernel.preset` | mkinitcpio preset |

> `/boot` is often VFAT, which does not support symlinks. Install
> `vmlinuz-vsx` as a **real file** (as shown above), not a symlink.

### Install from ELOV

```ini
[ELOV]
SigLevel = Optional TrustAll
Server = https://realv1sta.github.io/ELOV
```

```sh
sudo pacman -Sy
sudo pacman -S vsx-kernel vsx-kernel-headers
```

---

## Compressed swap with zram

The kernel provides zram with zstd, but activation is a userspace decision:

```sh
sudo modprobe zram
sudo zramctl --find --size 3G --algorithm zstd
sudo mkswap /dev/zram0
sudo swapon /dev/zram0
```

Check it with:

```sh
zramctl
swapon --show
```

On a 5.7 GiB machine, 2–3 GiB of zram is a sensible starting point. To make it
persistent, wire those commands into your init system (Visnux uses **dinit**, not
systemd, so `zram-generator` does not apply).

---

## Runtime checks

```sh
uname -r                       # 7.3.8-vsx
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
dmesg | grep -iE 'amdgpu|rtw88|nvme|firmware'
```

Expected governor: `schedutil`.

---

## Security posture

- KASLR and CPU mitigations enabled
- User namespaces and BPF enabled for sandboxed desktop applications
- No module signing and no lockdown LSM: this kernel is intended for a local,
  trusted machine with Secure Boot disabled
- Debug and fault-injection options are largely disabled for a smaller,
  quieter kernel

---

## Versioning

The source is vanilla Linux 7.3.8. The committed `.config` sets:

```text
CONFIG_LOCALVERSION="-vsx"
```

`CONFIG_LOCALVERSION_AUTO` is disabled, so builds produce exactly:

```text
7.3.8-vsx
```

The ELOV packages use `pkgver=7.3.8` and `pkgrel=1`.

---

## Licence and credits

The kernel source is licensed under **GPL-2.0-only**; see [`COPYING`](COPYING).
Upstream Linux is developed by the kernel community. VSX-specific work is the
configuration, packaging, and documentation in this repository.
