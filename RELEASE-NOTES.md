# Sparky Battery Detective v32.0

Report accuracy fixes: health and wear reporting is corrected, and app shares are capped at no more than 100%.

No function removed. Installs over the previous release and keeps the existing log and settings.

SHA-256:
- Sparky-Battery-Detective.apk: 6c6b5eef72234f60a832e85fdd825f5d578ca931dae5209c4c1f9ec198d71442
- Sparky-Battery-Detective-V32-source.zip: 039e997856aba30732dc92dc8875c0ea1489369c0046055a8e708accdc631ec8

---

# Sparky Battery Detective v31.0

Dashboard layout fix: battery percentage now appears once in the ring, charging and drain details wrap cleanly, and temperature, health and sample information is fully readable without clipping.

No function removed. Installs over the previous release and keeps the existing log and settings.

SHA-256:
- Sparky-Battery-Detective.apk: 130070b1112cb8d2ea67bc03d8a5ba9740b6d30c699572fd5dbbec44f0176830
- Sparky-Battery-Detective-V31-source.zip: 930e373e666ff06086958725d18eb0a0180df487deb6e7ecc36120fd8bafeee9

---

# Sparky Battery Detective v30.0

## Light/dark UI, logging fix and shared charging state

- **Light/dark UI:** the interface now supports light and dark appearance.
- **Logging fix:** battery logging is fixed.
- **Shared charging state:** live surfaces share the same charging state, so charging readings stay consistent.
- **Five Debug labels** are included.
- **Plain report header:** reports now use a plain header.
- Logging samples were observed in host and on-device checks.

Download `Sparky-Battery-Detective.apk` below (no version number in the filename).

SHA-256:

```text
ccfff530acfda7e2539bd2ec53fd22b856f88b7b7496cd1e53a810ec26a3fce6
```

Source ZIP SHA-256:

```text
667a3c85153b15561b2db401ef86edb3d5adc908d7a87ef2ebbd180f19d21a53
```

---

# Sparky Battery Detective v26.0

## Consistent live charging readings

Dashboard, Settings preview, charging overlay, screensaver and charging notification now share one live charging state, so decimal percentage, speed verdict and time to full agree. Time to full uses smoothed current, and Super fast needs about 20 seconds of continuous sampling, so one brief spike cannot swing the estimate. No new permissions or background work; auto logging remains off by default.

Installs over the previous version, keeping your log and settings. Host-tested, device test pending.

Download `Sparky-Battery-Detective.apk` below (no version number in the filename).

SHA-256:

```text
617362a92217a19518091cf13898d8b98a211cbdfdc00a78e7a24a73db352e07
```

Source ZIP SHA-256:

```text
24e99baed8409c83878a5c8cb2453687a2e5603acd962a797318f8be96af3c24
```

---

# Sparky Battery Detective v25.0

## Crash fix, separate History and Settings tabs

Fixed a crash when turning auto logging on during manual logging. History and Settings are now separate tabs. The Apps summary is richer, and the lock screen and charging display settings are clearer.

Installs over the previous version, keeping your log and settings. Host-tested.

Download `Sparky-Battery-Detective.apk` below (no version number in the filename).

SHA-256:

```text
d4c2063b5f9f6fa6e02967e0f685011d7edc622f1572aa5ab0eed451816c1042
```

Source ZIP SHA-256:

```text
cf19c9b916075bf9b3c6e1ab294d2a78de73dc72d43185e5e04100a9822e74ab
```

---

# Sparky Battery Detective v24.0

## Optional auto logging: leave it a week, see the evidence

Auto logging is off by default. Turn it on in History/settings and the app records about one sample a minute all day and night, including charging speeds and each charge session's actual time to 100%, keeps going when you close the app, and restarts after a reboot or app update. A small ongoing notification shows it is on, with Turn off; stopping also turns auto logging off so it cannot restart silently. Estimated cost is about 0.1 to 0.5% battery per day (estimate, not measured). No wake lock is held; Android may space samples out in deep sleep, and those gaps are marked in the log and treated as unknown, never guessed. Dashboard and Settings show the current state in plain text, and retention is checked once a day while logging so a chosen limit bounds the log.

Charge sessions now show start/end %, duration, average and peak watts, and actual time to 100% when reached; incomplete or still-charging sessions say so. New deep-dive cards cover worst rolling hours, signal (Wi-Fi and mobile, weak-versus-strong standby drain) and wakeups (honest proxy; the real wakelock list needs ADB/root and is not invented). Best and worst logged days join week/month summaries and the report, with forecast time left labelled as an estimate, cycle count, and charging cost when a tariff is entered.

Optional extras, all off by default and adding no extra wakeups: drain alert for fast standby drain, charge-limit alert at 80/85/90/95%, weekly summary notification, and an app-usage drain estimate that needs Usage Access (explained before granting; while off, usage data is not read at all; figures are estimates split by screen time, never exact per-app battery use).

No new permissions (8 total), no internet permission, no wake lock. Same package and signing key, installs over v23 keeping log and settings. Host-tested (238 tests), device test pending.

Download `Sparky-Battery-Detective.apk` below (no version number in the filename).

SHA-256:

```text
4022356684b2767df9d8e33a1241310ab1724fc96ee34a1c68a0e78ad7c4a392
```

---

# Sparky Battery Detective v23.0

## Deep-dive insights and print/PDF report

New Deep dive section on the Insights tab: standby drain split by Wi-Fi versus mobile data with Wi-Fi signal while asleep, voltage stability and load sag at matching battery levels, temperature bands with cool versus hot charging watts at 20-80%, what-was-on shares (Bluetooth, always-on display, Doze, battery saver, location), capacity trend with honest confidence, and evidence-linked actions only. Missing fields in older rows are unknown and excluded, never read as off; short logs say "not enough log yet" instead of inventing scores. Deep dive included in TXT/JSON/HTML exports. History/settings gains Print / Save PDF Report via Android's print screen. No new permissions, no internet permission, no wake lock, no extra background work. Same package and signing key, installs over v22 keeping log and settings. Host-tested, device test pending.

SHA-256:

```text
4e446680d7de390c28bd06ae4d570391949ef2ea4ef774ee0a5239ed646f531f
```

---

# Sparky Battery Detective v22.0

## Month/week reports count older log rows again

Fixed an undercount: log rows written by older versions, padded with empty fields when the CSV format grew, were being skipped by reports, History and exports' summaries even though the CSV export still contained them. Empty newer fields now read as unavailable instead of dropping the whole row, so week/month sample counts match the CSV. No new permissions, no internet permission, no wake lock. Same package and signing key, installs over v21 keeping log and settings.

SHA-256:

```text
253fe1c8838b9db79b5a0bda4abadac1d6b040b2956feac8fe369dbfcd33cc8f
```

---

# Sparky Battery Detective v21.0

## Plug in: is this charger slow?

Plug in and Sparky Battery Detective tells you straight away. It shows live watts, a plain Slow / Normal / Fast verdict, roughly how much charge you will gain in 30 minutes, and what common charger yours is behaving like. If it says Slow, try a different cable or charger and compare. Near full or when hot, charging slows down normally, so check around 20-70% for the fairest result.

## Polished Detective Ring icon

The V20 icon looked flat and unpolished, so it has been redrawn properly: gradient charging ring with rounded caps, glass lens with a soft highlight, gradient amber bolt, refined magnifier handle with collar, soft shadow and a gradient background. It was checked in squircle, circle and rounded-square launcher masks and at small home-screen sizes, and keeps a monochrome layer for Android themed icons. Preview sheet: `screenshots/icon-polished.png`.

## Much larger blue lightning shocks

Super fast blue now strikes like the concept: eight staggered lightning bolts hit diagonally well beyond the ring and across the charging screen, each forking into three branches, flashing and re-striking rapidly at fresh angles. The charging display gives the shocks an overflow canvas while the ring itself stays exactly where it was.

Check it without a super fast charger: tap the small **Debug** word at the very bottom of History/settings and cycle to test 3 of 3. Tap for next, long-press to close.

Animation redraws stay hard-capped at 12/20/30 fps, pause when hidden, and stop in Off/Reduce motion. **Pixel-shift burn-in protection** is unchanged. No new permissions: no internet permission, no wake lock.

## Decimal percentage while charging AND discharging

Watch the battery move in hundredths of a percent, such as 98.54% while draining or 82.16% while charging. Same package and signing key, so v21 installs over v20 and keeps your log and settings. To export, go to History/settings and tap Export / Share Report in Share Evidence at the top.

## Download

Download `Sparky-Battery-Detective.apk` below (no version number in the filename).

SHA-256:

```text
0a51f9ce1dabe51b6dd7154a879f1b6bb69bdd4590522f89ebc56c14d93155ee
```
