# SeatCraft Offline

Offline-first event seating charts, floor plans, and print-ready PDF packs for macOS and Windows.

Your `.seatcraft.json` project files stay on your computer forever. Never locked behind a cloud account, subscription, or read-only sunset.

- **Try free in browser (up to 40 guests):** https://seatcraft-offline.pages.dev/app/
- **Website & Pricing:** https://seatcraft-offline.pages.dev/
- **Prismm / AllSeated Migration Guide:** https://seatcraft-offline.pages.dev/prismm-alternative/
- **Privacy Policy:** https://seatcraft-offline.pages.dev/privacy/

## Download v1.1.0

This repository hosts official desktop installers, SHA-256 checksums, and release notes only. Source code is kept private.

| Platform | File | Notes |
| --- | --- | --- |
| Windows (x64, Recommended) | [`SeatCraft.Offline_1.1.0_x64-setup.exe`](https://github.com/xnmk1999/seatcraft-offline/releases/download/v1.1.0/SeatCraft.Offline_1.1.0_x64-setup.exe) | NSIS installer. Current-user install, supports 8 languages, no admin rights required. |
| Windows (x64, Enterprise IT) | [`SeatCraft.Offline_1.1.0_x64_en-US.msi`](https://github.com/xnmk1999/seatcraft-offline/releases/download/v1.1.0/SeatCraft.Offline_1.1.0_x64_en-US.msi) | MSI installer for managed deployments. Uninstall any prior NSIS install before switching to MSI. |
| macOS (Apple Silicon, 12.0+) | [`SeatCraft.Offline_1.1.0_aarch64.dmg`](https://github.com/xnmk1999/seatcraft-offline/releases/download/v1.1.0/SeatCraft.Offline_1.1.0_aarch64.dmg) | Not yet Apple-notarized: on first launch, right-click the app and choose Open (or allow it in Privacy & Security). |

### SHA-256 Checksums (`v1.1.0`)

```text
5df28d99e33a80aabbed3b1715f0ea6f3b58e325e4d195d0e766fb97f3941b5a  SeatCraft.Offline_1.1.0_aarch64.dmg
68c3490002ddda1d35ca86ca0a6c2bc73d98fcc3e602442f0fa5988fbed9d948  SeatCraft.Offline_1.1.0_x64_en-US.msi
f99a6a552f0eefd50f3269d1571572b65c65e15b15544baa5c1b6af16bd37967  SeatCraft.Offline_1.1.0_x64-setup.exe
```

Verify on Windows (PowerShell): `Get-FileHash <file> -Algorithm SHA256`  
Verify on macOS: `shasum -a 256 <file>`

## Highlights in v1.1.0

- **Zero-cloud `.seatcraft.json` ownership** with automatic `.bak.seatcraft.json` backups on save.
- **8 localized languages and sample weddings:** English, Spanish, Portuguese (BR), German, French, Korean, Japanese, and Simplified Chinese.
- **Local CSV/TSV guest importer:** auto-detects UTF-8, UTF-16LE, Windows-1252, and Shift-JIS; maps Prismm and AllSeated exports plus `+1` companions.
- **Deterministic auto-seat solver:** reproducible seeded simulated annealing supporting `sit_together`, `keep_apart`, `pin_table`, and wheelchair-slot rules.
- **Multi-room floor plan canvas:** drag, rotate, resize unlocked fixtures via 8 handles, switch fixture shapes (`rect`, `rounded`, `ellipse`, `diamond`), rich right-click context menus, and metric/imperial units.
- **Print-ready offline PDF packs:** scaled floor plans, alphabetical check-in lists, cut-grid place cards, and catering counts with bundled Noto Sans SC Regular (CJK-ready; Korean desktop prefers system Malgun Gothic).
- **Custom meal presets dropdown** with inline custom tag entry.

## Pricing (One-Time License, No Subscription)

- **Browser Demo:** Free (up to 40 guests, subtle PDF watermark)
- **Event ($29):** 1 event, unlimited guests, clean PDFs, 1 device
- **Solo ($59):** Unlimited events, 1 device
- **Pro ($99):** Unlimited events, up to 3 devices, custom PDF brand headers

Purchase a license at https://seatcraft-offline.pages.dev/#pricing. Opening and saving your `.seatcraft.json` files is never locked.

## Important Planning Disclaimer

For event seating layout planning only. Floor plans and summaries produced by SeatCraft Offline are NOT architectural, structural, fire-code, egress, occupancy, legal, or medical/allergy documents. Catering meal tags are opaque text labels counted for totals only and do not certify dietary safety.
