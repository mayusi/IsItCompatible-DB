# IsItCompatible-DB

Live compatibility database for the **Is It Compatible?** Android app — community-submitted reports for which emulator + preset combo works best for each game on each Android handheld SoC.

The app fetches this repo's `compatdb.json` over plain HTTPS once a day. No tokens, no auth, no telemetry.

## Repo layout

```
.
├── compatdb.json              # Canonical merged DB the app fetches
├── reports/                   # Individual report files (PR'd in, merged into compatdb.json by a bot)
├── presets/                   # Per-emulator preset tweaks (override bundled snapshot)
├── drivers/
│   └── index.json             # Driver registry override (rare)
└── .github/
    └── ISSUE_TEMPLATE/
        └── compatibility-report.md   # Template used by app's journal-share flow
```

## How reports get in

Two paths today:

1. **From the app** — User logs a result in Journal, ticks "Share with the community," app opens a pre-filled GitHub Issue with their device fingerprint + emulator + preset + FPS + stability + notes. They review and submit.
2. **From a PR** — Drop a `reports/<game-slug>-<emulator>-<device>.json` file matching the [DTO schema](https://github.com/mayusi/iSiTCompatible/blob/main/app/src/main/java/io/github/mayusi/isitcompatible/compatdb/CompatDbDto.kt) and open a PR.

Either way: a future GitHub Action will rebuild `compatdb.json` from `reports/*` on every merge to `main`.

## Privacy

Reports only carry what the user typed + the device's *coarse* hardware fingerprint (SoC family, GPU model, RAM, Android API). No serial numbers. No installed-app list. No personal data. The app **never** posts anything without the user clicking through GitHub's "Submit new issue" button in their own browser.

## License

MIT — same as the app. Use it, fork it, mirror it.
