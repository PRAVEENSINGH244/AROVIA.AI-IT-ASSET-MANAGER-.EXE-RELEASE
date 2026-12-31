# AROVIA IT Asset Manager — Windows Scanner (.EXE Releases)

Official binary release repository for **AROVIA IT Asset Manager** (`AROVIA.AI` · *A New Path to Growth*) Windows PC Hardware Inventory Scanner.

> **Note:** This repository distributes compiled Windows `.EXE` release builds only. Source code and ERP services are maintained separately.

---

## Latest Download

**[Download Latest Release (.EXE)](https://github.com/PRAVEENSINGH244/AROVIA.AI-IT-ASSET-MANAGER-.EXE-RELEASE/releases/latest)**

| Asset | Description |
| --- | --- |
| `AROVIA_IT_Asset_Manager.exe` | Self-contained 64-bit Windows desktop hardware scanner (no .NET install required) |
| `appsettings.json` | Optional reference config (server defaults are already embedded inside the `.EXE`) |

---

## Quick Start (3 Steps)

1. **Download & Run**
   Download the latest `.EXE` from the [Releases](https://github.com/PRAVEENSINGH244/AROVIA.AI-IT-ASSET-MANAGER-.EXE-RELEASE/releases/latest) page and double-click to launch it on the target Windows PC.
2. **Verify Enrollment Token**
   Paste the **Enrollment Token** sent by your IT Administrator (via email or ERP → *PC Scanner & Verify → Enrollment Tokens*) and click **Verify Token**.
3. **Scan & Upload**
   Click **Scan PC & Upload to Server**. Your hardware inventory is securely sent to the AROVIA IT Asset Manager ERP for verification.

---

## Key Features

- **Zero-Config Embedded Settings:** ERP server URL and branding are embedded inside the `.EXE` — works out of the box on lab and office PCs.
- **Unique-Data-Only Deduplication:** Uses a deterministic **SHA-256 hardware fingerprint** across both the local offline queue and the ERP server so repeated scans of unchanged PCs refresh timestamps instead of creating duplicates.
- **Automatic Background Health Check:** Silently monitors ERP server reachability every 30 seconds with live latency display in the header bar.
- **Offline Queue & Retry:** If a PC is temporarily disconnected from the ERP server, scans are saved safely as a single unique snapshot per hardware state and can be uploaded later via **Retry Queue**.
- **Hardware Components Explorer:** Category chips (`Compute & GPU`, `Memory`, `Storage`, `Board & BIOS`, `Network & Audio`), live search filter, asset status badges, and one-click **Export JSON**.
- **Built-in Auto-Updater:** Checks this repository for newer GitHub Releases automatically.

---

## System Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **Runtime:** None required (self-contained single-file build)
- **Network:** Access to the configured AROVIA IT Asset Manager ERP Server URL

---

## Troubleshooting

| Issue | Resolution |
| --- | --- |
| **Token Required / Not Verified** | Ensure you copied the full `ARV-...` enrollment token from your Branch/Dept Head email or ERP and that it has not expired or been revoked. |
| **Invalid device credentials** | Happens if the PC was previously enrolled with a different server URL. Click **Reset Device**, enter a valid token for the current server, and scan again. |
| **Scan saved to Offline Queue** | The ERP server was unreachable or the device is not enrolled yet. Once online and enrolled, click **Retry Queue**. |

---

## Privacy Notice

This application collects **hardware inventory information only** (CPU, motherboard, BIOS serial, RAM, storage, GPU, network adapters, OS version, hostname, and local IP). It does **not** access, collect, or store passwords, browser history, or personal files.

---

## Release Versioning

Builds follow the versioned ERP release cycle (currently **v1.9.3**):
- **GitHub Tag Format:** `vX.Y.Z` (e.g., `v1.9.3`)
- **Executable Naming:** `AROVIA_IT_Asset_Manager.exe` (or `AROVIA_IT_Asset_Manager_vX.Y.Z_YYYY-MM-DD.exe`)

© **AROVIA.AI** — *A New Path to Growth*
