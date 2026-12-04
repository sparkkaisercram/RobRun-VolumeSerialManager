# 💽 RobRun-VolumeSerialManager

<div align="center">

### A C++20 NTFS & exFAT Volume Serial Number (VSN) inspector and partition identifier utility with automatic boot-sector backups for Windows 10 & 11.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-VolumeSerialManager" src="https://i.postimg.cc/xdP231SH/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-VolumeID.zip">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./button2.svg">
      <img src="./button2.svg" alt="Download RobRun-VolumeID" width="340">
    </picture>
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-VolumeID.zip"><b>Direct Download: RobRun-VolumeID.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Cloned an SSD and now two partitions share an identical Volume Serial Number?** Inspects every mounted NTFS/exFAT drive's 32-bit VSN (`XXXX-XXXX`), backs up the original volume boot sector, and applies a clean unique serial.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Reboot Windows after updating a partition's Volume Serial Number.** Windows caches mounted volume serials in the kernel object manager until the next system restart.

## Quick start

1. **Grab** the newest `RobRun-VolumeID.zip` from [Releases](../../releases/latest/download/RobRun-VolumeID.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-VolumeID`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Launch** `RobRun-VolumeID.exe`.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-VolumeID.exe`.

```text
RobRun-VolumeSerialManager/
├── RobRun-VolumeID.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── volumes.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/volumes.toml`:

```toml
[volumes]
target_drives     = ["C:", "D:"]
filesystem_filter = "NTFS"
generate_mode     = "random_hex" # random_hex | custom

[safety]
backup_bootsector = true
verify_checksum   = true

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-VolumeID.zip`) before running `RobRun-VolumeID.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-VolumeID.exe` and apply your `config/profiles/volumes.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-VolumeID.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    DRV[Mounted Volumes C:..Z:] --> FS[NTFS / exFAT Header Reader]
    FS --> BAK[512-Byte Boot Sector Backup]
    BAK --> GEN[8-Digit Hex VSN Generator]
    GEN --> WRT[Direct Volume VSN Writer]
    WRT --> VER[Header Checksum Verification]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 NTFS and exFAT volume serial reader
- [x] RobRun `volumes.toml` batch drive configuration
- [x] Automatic 512-byte boot sector backup before modification
- [x] 1-click restore of original factory volume serial
- [ ] GPT Partition GUID inspection view
- [ ] VHD / VHDX virtual disk image mounting support

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-vsn-v1.2`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/volumes.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft NTFS Technical Reference](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview)** — NTFS Volume Boot Record (VBR) field layout

---

**If this project helps you, consider giving it a ⭐**
