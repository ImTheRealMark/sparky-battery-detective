# Sparky Battery Detective

**Is it an app draining your battery, a weak charger, weak signal, or the battery itself wearing out? Find out on the phone: it logs battery drain minute by minute, so you can see exactly when and how fast it falls. No ADB, no PC, no account, no internet permission, no ads, no tracking.**

> **Plug in and know straight away if your charger is slow.** Live battery-side watts and mA, a plain Slow / Normal / Fast / Super fast verdict, roughly how much charge you will gain in 30 minutes, and a YOU NOW marker on a common-charger scale. Slow? Try a different cable or charger and plug in again to compare. Near full or hot, every charger slows down, so 20-70% is the fairest check.

> **New in V32: report accuracy fixes.** Health and wear reporting is corrected, and app shares are capped at no more than 100%. No function removed; installs over the previous release and keeps the existing log and settings.
>
> **New in V31: dashboard layout fix.** Battery percentage now appears once in the ring, charging and drain details wrap cleanly, and temperature, health and sample information is fully readable without clipping. No function removed; installs over the previous release and keeps the existing log and settings.
>
> **New in V30: light/dark UI, logging fix and shared charging state.** The interface now supports light and dark appearance, battery logging is fixed, and live surfaces share the same charging state so readings stay consistent. There are five Debug labels, reports use a plain header, and logging samples were observed in host and on-device checks.
>
> **New in V26: consistent live charging readings.** Dashboard, Settings preview, charging overlay, screensaver and charging notification now share one live charging state, so decimal percentage, speed verdict and time to full agree instead of drifting apart. Time to full uses smoothed current, so one brief spike cannot claim a much shorter charge. **New in V25: crash fix and separate History and Settings tabs.** Fixed a crash when turning auto logging on during manual logging. History and Settings are now separate tabs, the Apps summary is richer, and the lock screen and charging display settings are clearer. **New in V24: optional auto logging.** Off by default. Turn it on in Settings and the app records about one sample a minute all day and night, including every charging session with average/peak watts and the actual time to 100%, keeps going when you close the app, and restarts after a reboot. Estimated cost is about **0.1 to 0.5% battery per day (estimate, not measured)**; no wake lock is held, a small notification shows it is on with a Turn off button, and any gaps Android forces in deep sleep are marked in the log and treated as unknown, never guessed. Leave it on for a week and the report can show your worst hours, best and worst days, overnight drain, signal and heat evidence, health trend and forecast time left.

**Start in 30 seconds**

1. Install `Sparky-Battery-Detective.apk` from Releases (updates install over earlier versions and keep your log).
2. For a one-day test, tap **Start Logging**, use the phone normally, include one night unplugged.
3. For the full picture, turn on **Auto logging** in Settings and leave it a week. Set retention to 30 days there if you want the log bounded.
4. Plug in any time to check charger speed live on the Charging tab.
5. To export, go to **History** and tap **Export / Share Report** in **Share Evidence** at the top: plain-English TXT, minute-by-minute CSV, JSON and an HTML chart report, plus print/PDF.

**What the evidence covers**

- **Drain, separated properly:** screen-on, screen-off and overall %/hour, worst rolling hours, overnight and sleep stretches, Doze time, sudden drops, best and worst logged days.
- **Charging, measured:** live watts/mA, slow-charger verdict, every charge session with start/end %, duration, average and peak watts, actual time to 100% when reached (incomplete sessions say so), charger leaderboard you can label by charger/cable, charge curve by level, dropouts, and charging cost only if you enter your electricity tariff.
- **Why it drains:** standby drain on Wi-Fi versus mobile data, Wi-Fi and mobile signal strength with weak-signal standby cost, heat bands and cool-versus-hot charging watts, voltage stability and load sag, and what was on (Bluetooth, always-on display, Doze, battery saver, location).
- **Health, never invented:** estimated full capacity with honest confidence, capacity and health trend, phone-reported cycle count where supplied, estimated equivalent full cycles for the logged period only, and a forecast of time left labelled as an estimate with its basis.
- **Optional extras, all off by default:** auto logging, drain alert, charge-limit alert (80/85/90/95%), weekly summary notification, and an app-usage drain estimate that needs Usage Access permission (explained before you grant it; while off, usage data is not read at all). Alerts are checked only on the logging minute tick, so they add no extra wakeups.
- **Decimal battery percentage while charging AND discharging**, for example 98.54% draining or 82.16% charging, updated every second while the app is open. It is an estimate (phones do not report hundredths directly), explained in the app details; the percentage itself carries no est. label.
- **Pixel-shift burn-in protection** in the optional charging display: the whole display moves slightly on a timer (30 seconds to 5 minutes, small/medium/large, or off) with frame-rate-capped effects that pause when hidden. It reduces burn-in risk; no screen-on display can promise zero risk, and dimmer is safer.
- **Honest limits:** per-app exact battery use and the wakelock/wakeup list need ADB/root, so they are not invented. Wakeups show screen-on/unlock counts and a clearly labelled high-current screen-off proxy instead. Missing readings say unavailable, short logs say "not enough log yet", and no score appears without evidence.

## Screenshots

![Polished Detective Ring icon](screenshots/icon-polished.png)

Real device screenshots, cropped to remove app-usage names and notifications:

| Dashboard | Charging | Insights |
|---|---|---|
| ![Real dashboard showing decimal percentage while discharging, health, drain tiles and timeline](screenshots/real-dashboard.jpg) | ![Real Charging tab showing amps versus watts, live metric cards and charge time](screenshots/real-charging.jpg) | ![Real Insights tab showing verdict, forecast and health confidence](screenshots/real-insights.jpg) |

| History calendar | Settings and live preview | Metric graph |
|---|---|---|
| ![Real History tab showing export controls and calendar](screenshots/real-history.jpg) | ![Real settings showing pixel-shift controls, show or hide tiles and sticky live preview](screenshots/real-settings-live-preview.jpg) | ![Real voltage metric graph with average, lowest, highest and time ranges](screenshots/real-metric-graph.jpg) |

Charging-display previews with example readings:

| Dashboard | Insights and charging | Charging display preview |
|---|---|---|
| ![Battery Detective dashboard with charging hero and timeline](screenshots/dashboard.jpg) | ![Insights, forecasts and charging diagnostics](screenshots/insights-charging.jpg) | ![Optional charging display preview with example readings](screenshots/charging-display.jpg) |

| Slow charging (red wavy glow) | Fast charging (green orbit) | Super fast estimate (blue electric arcs) |
|---|---|---|
| ![Slow charging display preview, red wavy glow rings](screenshots/charging-slow.jpg) | ![Fast charging display preview, green orbit dots](screenshots/charging-normal.jpg) | ![Super fast charging display preview, blue electric arcs and sparks](screenshots/charging-super.jpg) |

*Preview images with example readings, drawn to match the in-app procedural effects. Pixel shift moves the whole display while it is shown, so a still image cannot show the burn-in protection working; use Test pixel shift in the app. Your figures come from your own logged samples.*

## What it does

- **Spot a slow charger or cable as soon as you plug in.** Live battery-side watts and mA, a plain Slow / Normal / Fast / Super fast verdict, rough gain in 30 minutes, and a YOU NOW marker on a common-charger scale. Swap the cable or charger, plug in again, and see if the watts improve.
- **Live decimal percentage, charging and discharging.** Two-decimal estimate on the dashboard and charging display, updated every second while the app is open. See charge rise or battery drain between Android's whole-percent steps. It is an estimate because phone fuel gauges do not report hundredths directly; that is explained in the app details, with no est. label beside the percentage.
- **Drain rates, separated properly.** Screen-on, screen-off and overall drain in %/hour, from regular one-minute samples only. Lock/unlock instant rows are counted separately and excluded from the maths, so they cannot skew the rates.
- **Sleep evidence.** Longest screen-off stretch, every 30-minute-plus sleep stretch with %/hour, Doze/device-idle time and charge-counter change in mAh.
- **Health evidence, never invented.** Estimated full capacity from the charge counter, design capacity for known exact models (unknown models are never guessed; you can enter it yourself), phone-reported cycle count where the manufacturer supplies it, and estimated equivalent full cycles for the logged period only, clearly labelled as not a lifetime count.
- **Top apps by screen time** (optional Usage Access), with a richer Apps summary and the exact usage window dates. Android does not share per-app exact battery use with normal apps, so the app shows screen time and says so, instead of inventing battery figures.
- **Context during the log.** Temperature, voltage, current, network, Wi-Fi signal, radios, refresh rate, thermal state, memory and storage, sampled cheaply once a minute. Expensive per-app queries run only when you open or export.
- **Shareable evidence.** To export, go to **History** and tap **Export / Share Report** in **Share Evidence** at the top. One tap exports a plain-English TXT summary, the full minute-by-minute CSV, a JSON file with verdict evidence and every sample, and an HTML chart report. Clearing a log keeps one previous log, and exports compare current vs previous.

## Charging analysis

**Plug in and it tells you if charging is slow.** The Charging card shows what the phone is actually taking, in plain English, so a weak charger, bad cable or laptop USB port is easy to spot:

- **Live charging current (mA) and battery-side watts** (battery volts × battery amps, approx). This is what reaches the battery, not the charger's printed rating, and the app says so.
- **Charger comparison in plain English.** Verdict tiles (Speed, Measured now, Gain in 30 min, Taking power like) plus a common-charger scale: 0.5A wall/laptop USB (2.5W label, very slow), 2.4A normal charger (12W), 3.1A charger (15.5W), 15W wireless pad, Samsung 25W and 45W Super Fast. Each row shows the label and the rough battery-side watts usually seen, and your live reading is marked YOU NOW. Battery-side watts read below the label; near full or hot, every charger slows down, so compare at 20-70% for the fairest test.
- **Charge sessions with average and peak mA/watts**, plus average and peak across the whole log.
- **Estimated time to full**, from your logged charging speed, labelled rough because charging slows near full.
- **Fastest measured vs max possible.** Max possible is only ever a bundled manufacturer spec for known exact models, or a value you enter yourself. Unknown model means the app says unknown and claims nothing.
- **Screen-off charge test.** Tap Start, lock the screen, leave it 10+ minutes, tap Finish. You get average/peak mA and watts, %/hour and charge-counter mAh with the screen off, which is how the phone charges fastest. Sampling uses the existing logging service, once a minute, no wake lock.
- **Plain-English verdict.** Slow / Normal / Fast / Super fast (estimate), measured watts and mA, and rough % gained in 30 minutes. Fast charging raises voltage, so watts are the main comparison, not amps alone.
- **Label and compare chargers.** Name the last charge session (e.g. "Kitchen 3.1A charger, short cable"), then compare sessions by average watts. Also: fastest 20-80% charge time, thermal-throttling note (average watts below 35 °C vs 40 °C+), charge curve by battery-level band, charging dropout count, wired/wireless label, battery-side kWh with cost only if you enter your tariff, and an optional 80% reached alert while logging.
- **Search the official spec.** One button opens a Google search for your exact manufacturer and model plus "official specifications maximum charging watts amps" in your browser, only when tapped. A second button copies that search term plus a charger comparison term. The app itself has no internet permission and sends nothing.

## New in V32: report accuracy fixes
- Health and wear reporting is corrected.
- App shares are capped at no more than 100%.
- No function removed. Installs over the previous release and keeps the existing log and settings.

## New in V31: dashboard layout fix

- Battery percentage now appears once in the ring.
- Charging and drain details wrap cleanly.
- Temperature, health and sample information is fully readable without clipping.
- No function removed. Installs over the previous release and keeps the existing log and settings.

## New in V30: light/dark UI, logging fix and shared charging state

- **Light/dark UI:** the interface now supports light and dark appearance.
- **Logging fix:** battery logging is fixed.
- **Shared charging state:** live surfaces share the same charging state, so charging readings stay consistent.
- **Five Debug labels** are included.
- **Plain report header:** reports now use a plain header.
- Logging samples were observed in host and on-device checks.

## New in V26: consistent live charging readings

Every live surface now reads the same shared charging state: dashboard hero, Settings live preview, charging overlay, Dream screensaver and the optional charging notification show the same decimal percentage, speed verdict and smoothed time to full. Sustained watts are time-normalised, Super fast needs about 20 seconds of continuous sampling, and one brief current spike no longer swings the estimate. No new permissions, timers or background work; auto logging remains off by default. Installs over the previous version, keeping your log and settings. Host-tested, device test pending.

## New in V25: crash fix, separate History and Settings tabs

- **Crash fixed.** Turning auto logging on during manual logging no longer crashes the app.
- **History and Settings are now separate tabs.** History holds the log, calendar and export; Settings holds auto logging, charging-display and lock-screen choices.
- **Richer Apps summary** and clearer lock screen and charging display settings.
- Installs over the previous version, keeping your log and settings. Host-tested.

## New in V24: optional auto logging, alerts and deeper evidence

- **Auto logging (off by default)** in Settings: about one sample a minute all day, including charging speeds and each session's actual time to 100%, survives closing the app, restarts after reboot and app updates, small ongoing notification with Turn off. Estimated cost about 0.1 to 0.5% battery per day (estimate, not measured). No wake lock; Android may space samples out in deep sleep and those gaps are marked and treated as unknown. The dashboard and Settings show the current state in plain text. Retention (keep all / 7 / 30 / 90 days) is now also checked once a day while logging, so a week of auto logging stays bounded if you chose a limit.
- **Charge sessions completed:** start/end %, duration, average and peak watts, actual time to 100% when reached; sessions that unplug early or are still charging say so instead of claiming a time. Plug/unplug rows pin session start and end.
- **New deep-dive cards:** worst rolling hours, signal (Wi-Fi and mobile, weak-versus-strong standby drain), and wakeups (honest proxy; the real wakelock list needs ADB/root and is not invented). Best and worst logged days join week/month summaries and the report, alongside forecast time left (estimate with basis), cycle count, and charging cost when you entered a tariff.
- **Optional alerts, off by default, no extra wakeups:** drain alert for fast standby drain (3/5/8% in an hour, at most once per 6 hours), charge-limit alert at 80/85/90/95%, and a weekly summary notification. All checked only on the existing logging minute tick.
- **Optional app-usage drain estimate, off by default:** needs Usage Access, explained before granting; while off, usage data is not read at all. Figures split logged screen-on drain by screen time and are labelled estimates, never exact per-app battery use.
- No new permissions (8 total), no internet permission, no wake lock. Same package and signing key, installs over V23 keeping log and settings.

## New in V23: deep-dive insights and print/PDF report

The Insights tab gains a Deep dive section, all worked out from your own log on the phone:

- **Standby drain by connection**: screen-off drain on Wi-Fi versus mobile data, plus average Wi-Fi signal while asleep. Each side needs 30+ minutes logged before a rate is shown.
- **Voltage stability**: voltage range and load sag, comparing heavy draw with light draw at the same battery level so a low battery is not mistaken for sag.
- **Heat and charging**: time in each temperature band, and cool versus hot charging watts at 20-80% so near-full taper is not mistaken for heat throttling. Both sides are needed before any throttling claim.
- **What was on**: Bluetooth, always-on display, Doze, battery saver and location shares, counting only samples where each was recorded.
- **Capacity trend confidence**: early versus late estimated full capacity with wild readings rejected, and confidence tied to reading count and log span, never high from a handful of points.
- **What to try**: only actions your own log supports, each with its numbers. Nothing is recommended without evidence.

Missing fields in older log rows count as unknown and are left out, never read as off or zero. Short logs say "not enough log yet" with the counts so far instead of inventing a score. The deep dive is included in TXT, JSON and HTML exports, and History gains **Print / Save PDF Report** using Android's print screen. No new permissions, no internet permission, no wake lock, nothing extra running in the background: analysis runs only while the app is open, print only when tapped. Same package and signing key, installs over V22 keeping log and settings.

## New in V21: polished icon, much larger blue shocks

The Detective Ring icon is redrawn with gradients, a glass lens, refined handle and soft shadow, checked in launcher masks and at small sizes (`screenshots/icon-polished.png`). Super fast blue lightning now strikes diagonally well beyond the ring across the charging screen, forking and re-striking rapidly at fresh angles, with the same frame caps and pixel-shift protection.

## New in V20: new Detective Ring app icon

- **New app icon.** The old generic white battery is replaced by the **Detective Ring**: the in-app charging ring doubles as a magnifying glass, with an amber bolt in the lens and a green handle. It says detective and battery in one shape and stays readable at home-screen size.
- Three original concepts were drawn and compared (Detective Ring, Decimal Lens, Sparky Sleuth); Detective Ring won on small-size readability. Concept sheet: `screenshots/icon-concepts.png`.
- Adaptive icon with a monochrome layer for Android themed icons. Pure vector, no image assets, no extra size or battery cost.
- Same package and signing key, so V20 installs over V19 and keeps your log and settings. The home-screen icon changes after update; if the old icon lingers, remove and re-add the shortcut.

## New in V19: rapid blue lightning shocks, cleaner percentage

- **Super fast blue effect fixed.** The V18 blue arcs followed the circle and changed slowly. V19 replaces them with rapid lightning shocks: seven staggered bolts strike across the ring and outward at diagonal angles (up to about 53 degrees off straight-out), fork into branches, flash white-hot and die in about 145 milliseconds, then strike again at a fresh angle. Deviated sparks included. The faint jagged ring stays underneath; the orbit ring is removed for blue so the shocks stand out. Check it any time with the hidden **Debug** word at the bottom of Settings (super fast is test 3 of 3).
- **No est. label beside the percentage.** Dashboard, charging display and notification now show a clean decimal percentage, and the ring caption reads SUPER FAST CHARGING. The decimal percentage and Super fast verdict are still estimates; that is explained in the app details (Amps vs watts card and charging evidence) and in this README, instead of a label on every reading.
- Animation redraws stay hard-capped at 12/20/30 fps, pause when hidden, and stop in Off/Reduce motion. Bolt counts are bounded and nothing is allocated per frame. Pixel-shift burn-in protection unchanged. No new permissions, no internet permission, no wake lock.
- Same package and signing key, so V19 installs over V18 and keeps your log and settings.

## New in V18: concept charging effects and hidden Debug test

- **Charging effects closer to the concept.** Ambient coloured halo spilling onto the black background and a white-hot core line in the neon ring. Slow charging: red smoky wavy rings (three layers plus a faint inner echo) breathing with embers drifting up. Normal/fast: green orbit dots with trails and bright centres, guide dots and a rotating dashed outer ring. Super fast: blue jagged electric ring hugging the arc, branching lightning arcs with white cores, and sparks flying out (reworked into rapid outward shocks in V19). All drawn procedurally in code, no images, no assets.
- **Hidden Debug test.** Tap the small **Debug** word at the very bottom of Settings to cycle all three test screensavers with example readings: slow red 34.16%, normal green 58.42%, super fast blue 84.16%. It auto-advances every 4 seconds, tap for next, long-press to close. Readings are examples, labelled DEBUG on screen, never measured data.
- **Pixel shift and battery caps kept.** The whole display, Debug label included, still pixel-shifts on your interval/amount. Animation redraws stay hard-capped at 12/20/30 fps (Low/Normal/High), pause when hidden, and stop in Off/Reduce motion. Effect loop counts are bounded and nothing is allocated per frame; the screen being on and its brightness remain the main battery cost.
- Same package and signing key, so V18 installs over V17 and keeps your log and settings. No new permissions, no internet permission, no wake lock.

## New in V17: export directions under logging

- Under the **Start Logging** button, the app now says: **"To export, go to History and tap Export / Share Report in Share Evidence at the top."**
- The export card itself also says **"Export is here in History"**, so the location is clear when you arrive.
- No behaviour, permission or battery change. Same package and signing key, so V17 installs over V16 and keeps your log and settings.

## New in V16: charging verdict tiles and charger comparison

- **Charging Diagnostics is no longer a text wall.** Dashboard and Charging show four verdict tiles first: Speed, Measured now (watts and mA), Gain in 30 min, and Taking power like. The full evidence (sessions, curve, dropouts, energy, max possible) is behind one Show full charging evidence tap. Nothing was removed.
- **How fast is this charging?** A common-charger scale marks your live reading: 0.5A wall/laptop USB, 2.4A normal, 3.1A, 15W wireless, Samsung 25W Super Fast and Samsung 45W Super Fast, each with label watts and rough battery-side watts usually seen.
- **Honest caveat in the app.** Battery-side watts read below the charger label (heat losses, phone limit, taper near full). At 98% even a fast charger takes little, so the tile says near full: slowed instead of blaming the charger. Fairest comparison is at about 20-70%.
- **Ring percentage auto-fit.** Centre percentage is smaller and fits inside the ring with margin at every size and thickness, smallest in the red slow state where the wavy glow intrudes most.

## New in V9: dashboard, live graphs and smart reporting

- **Six-tab layout:** Dashboard, Charging, Insights, Apps, History and Settings. The Dashboard hero shows the ring, charging state, rough % gain in 30 minutes, watts/mA and health/forecast/cycle pills, then the battery timeline, insights, charging diagnostics and app activity summaries.
- **Decimal percentage estimate while charging and discharging** (for example 70.42%) from the charge counter, estimated full capacity and measured current. It is an estimate, kept in step with Android's whole percentage.
- **Live sparkline cards** for voltage, current, watts and temperature. Tap any card for its detail graph with 10m / 1h / 6h / whole-log ranges, average/lowest/highest and a plain-English explanation. Sparklines use samples already logged; live values refresh only while the app is open.
- **Charging power by battery level** bars and a **charging profile** graph (watts plus temperature) from logged charging samples, so taper, weak chargers and heat are easy to see.
- **Charger leaderboard.** Labelled charger/cable sessions ranked by measured average battery-side watts, with peak, session and sample counts. Unlabelled sessions group by plug type.
- **Clearer charge-time estimates.** This-session time to 80% and full (from live current) is kept separate from typical time from your log, with taper/heat caveats. No contradictory single number.
- **Health confidence and trend.** Estimated capacity with reading count, confidence and "charge to 100% for a better estimate" guidance, plus a daily health-trend graph. Percentages are a guide, not an exact lab result.
- **History calendar.** Tap any day for that day's data and insights, with drain-heat dots (● low, ●● medium, ●●● high) and ⚡ for days the battery charged. Day comparison against the previous logged day and the previous week's screen-off average.
- **Week and month summaries** with a weekly anomaly summary: sudden drops, hot days, worst screen-off drain, high-current screen-off minutes and charging dropouts.
- **Retention and storage.** Keep all samples or only the last 7, 30 or 90 days. Log storage size and approximate size per logged day are shown. Retention is checked when you open the app or change the setting, never in the logging loop.
- **Export a day, week or month.** Period exports contain only that period's CSV rows plus summary, JSON and HTML, including daily rollups, charger leaderboard, health trend and weekly anomalies.

## New in V10: optional charging display

- **Off by default.** Settings has a Charging display card with Off, Screensaver and Overlay modes.
- **Screensaver mode** is a proper Android DreamService. Choose Sparky Battery Detective in Android screensaver settings; Android decides when it starts, usually while charging and idle.
- **Overlay mode** is separate and explicit. It only runs after you choose Overlay, grant Android overlay permission, and plug in. Tap it to dismiss; unplugging stops it; a visible notification has a Stop button.
- Shows clock/date, decimal percentage estimate where trustworthy, charging verdict, temperature, voltage, estimated time to full, watts and mA.
- Colour choices, font styles, text sizes and brightness/dim choices. The whole display moves slightly every minute to reduce pixel burn-in.
- **Lock-screen limit (settings clearer in V25):** neither mode replaces Samsung/Android's secure lock screen or bypasses unlocking. Screensaver is controlled by Android. Overlay may appear over other apps and, where Android/Samsung allows, the lock screen, but secure lock-screen parts can still hide it. Anyone who can see the phone can see these battery stats while it is shown.
- Screen-on displays use extra battery. Dim is recommended. No internet permission or wake lock is added; overlay permission is declared for the optional mode and only requested when you tap Grant.

## New in V11: live decimal, taper-aware ETA, charging notification, customisation

- **Smoother, more accurate decimal percentage.** Compared side by side with AmpereFlow and Samsung, the old figure jumped in coarse charge-counter steps and could sit outside Android's whole-percent band (81.0% beside an 80% ring). V11 integrates the measured current between readings, eases back to the charge counter when it steps, clamps to the whole-percent band, shows two decimals, and refreshes every second while the app is open using a light battery-only reading. Still an estimate, explained in the details.
- **Taper-aware time to full.** Straight-line maths said 17 minutes where Samsung said 27. V11 models the slow-down near full (about 26 minutes for that case) in the hero, charging display, notification and ETA split. The 30-minute gain can no longer exceed the charge remaining.
- **Super fast verdict (estimate).** Sustained battery-side watts of about 18W or more over time, not one spike. Samsung Super Fast Charging (25W/45W) is the charger's rating at 9V or more; watts reaching the battery at about 4V read lower, so about 14-18W here can still be a 25W Samsung charger working properly. The app explains this where the verdict appears.
- **Charging-state colours and animation.** Slow charging: red smoky wavy rings, gentle pulse, rising embers. Normal/fast: green orbit dots and rotating dashed ring. Super fast: blue jagged electric ring, branching arcs and sparks. Plugged in but not charging: amber. Colour mode can be switched to a custom colour override; animation still follows speed.
- **Optional live charging notification, off by default.** Decimal percentage, watts, mA, taper-aware time to full and temperature in the shade while plugged in, with progress bar and Turn off action. No wake lock: Android battery broadcasts plus a 30-second tick that does not wake a sleeping phone. Stops on unplug. Logging does not need to be on.
- **Charging display customisation.** Ring thickness (thin to extra thick), ring style (full ring, gap at bottom, flat ends), clock position (top, below ring, bottom), show/hide clock, date, temperature, voltage and estimate cards and watts line, pixel-shift interval (30 seconds to 5 minutes, or off) and amount (small/medium/large), brighter Medium default, narrower metric cards, and ring text that auto-fits so long decimals never overlap the arc. Preview button shows the display with your settings any time; Test pixel shift steps through all 12 positions.
- **EFC wording fixed.** The logged equivalent-full-cycles figure now reads "about 0.26" instead of a tilde that looked like a minus sign, and is clamped so it can never show negative.

## New in V12: animated charging effects, pixel-shift burn-in protection

- **Pixel-shift burn-in protection (key feature).** The whole charging display shifts position on your chosen interval (30 seconds / 1 / 2 / 5 minutes, or off) and amount (small / medium / large), cycling through 12 bounded positions. Nothing stays on the same pixels. Test pixel shift in settings previews every position.
- **Procedural charging animations, drawn in code, no images.** Slow charging: red wavy glow rings breathing with drifting embers. Normal/fast: green orbit ring with flowing dots, trails and particles. Super fast (estimate, sustained watts): blue electric arcs that crackle and re-seed about 8 times a second, with sparks. A lightning bolt sits above the decimal percentage.
- **Animation settings.** Off, Reduce motion (still glow, no movement), Low, Normal or High. Android's system animator-off setting is honoured and caps motion at Reduce motion. Custom colour override still works; the effect shape follows charging speed.
- **Frame-rate capped and pauses when hidden.** Redraws are hard-capped at 12 fps (Low), 20 fps (Normal) or 30 fps (High), well under a 120 Hz screen. Animation pauses when the display is hidden or detached and stops entirely in Off/Reduce motion. Nothing animates in the background.
- **Effect glow dim.** Separate Very dim / Dim / Medium / Bright control for the glow and effects, on top of the overall display brightness, so you can keep numbers readable with a faint effect.
- **Battery cost, honestly.** A screen-on charging display uses extra battery mainly because the screen is on; brightness matters most. Animation adds capped redraws of one ring-sized area while visible only. The app does not measure the exact cost and does not claim a figure: it varies by phone, brightness and refresh rate. To measure yours, compare screen-on drain in the log for 30 minutes with animation Off versus Normal at the same brightness. Off/Reduce motion and dimmer glow use the least.

## New in V13: AmpereFlow feature check, timeout, shortcuts, widgets and formats

V13 was checked feature by feature against AmpereFlow's public Play listing. The safe, local-only gaps were added; ads, subscriptions, tracking, device comparison uploads, startup/wake-lock monitoring and locked insights were deliberately not copied.

- **Charging-display timeout.** Never (default, preserving V12 behaviour), 1, 5, 10, 30 or 60 minutes. Overlay stops at the timeout and stays off for that plug-in until unplug/replug or you explicitly choose Overlay again. Screensaver blanks to black, hides stats/animation and stops updating except a once-a-minute unplug check. Pixel-shift burn-in protection still applies while the display is visible.
- **Optional torch and camera shortcuts.** Off by default in charging-display settings. Torch uses Android torch mode, needs no camera permission and takes no photos. Camera opens the system camera after dismissing the display; it does not bypass the lock screen. Anyone nearby can tap shortcuts you enable, so leave them off if that is not acceptable.
- **Widget styles and metrics.** Classic, Compact, Detailed and Graph home-screen widget styles, sharing one chosen metric: screen-off drain, charging power, current, temperature or voltage. Graph draws the last 120 regular logged samples for the chosen metric (battery percent for drain). Widgets never poll; they update on log samples, plug/unplug, system widget updates and style/metric changes.
- **Notification format choices.** Detailed (V12 wording), Compact, Percent + watts, Percent + time, or Minimal (no progress bar) for the optional live charging notification. Changing format refreshes it immediately if it is already showing.
- **Speedometer styles.** Ring, Gauge (270-degree arc, ticks and needle), Segments, or Minimal arc, shared by the dashboard hero and charging display. Existing ring thickness/style, auto red/green/blue charging colours, animation caps and custom colour override still apply; Minimal removes effects for the quietest display.
- **Already covered before V13:** live watts/mA, fast/super-fast estimate, charger/cable comparison, time to 80%/full, health/capacity/trend, detailed metric graphs, charging power by level, charge sessions/history/calendar, charger leaderboard, AC/USB/wireless labels, temperature/voltage, decimal percentage, 80% alert while logging, charging animation/customisation and AMOLED-friendly optional display.
- **Not copied:** same-model device comparison (would need uploaded/shared data), ads/in-app purchases/locked Pro insights, always-on background monitoring, run-at-startup and prevent-sleep behaviour. Battery Detective remains local-only with no internet permission, account or tracking.

## New in V14: preview flashing, decimal sticking and pill fixes

- **One charging display at a time.** Android screensaver preview no longer flashes and vanishes when the in-app mode says Overlay: the screensaver wins and stops the overlay. In-app preview stops the overlay too, and the overlay cannot restart over either. Mode Off shows a plain explanation in the screensaver instead of flashing.
- **Decimal no longer parks at x.99.** When Samsung's whole percent lags the fuel gauge near full, the estimate limit creeps at about the real charging rate after a short dwell, mirrored while discharging. Still an estimate, no jump when the whole percent catches up.
- **Status pill no longer clipped** under the ring; hero pills use full width and ellipsise cleanly.
- **Tap the health pill** for a plain-English EFC explanation (total charge used in whole batteries, this log only).

## New in V15: bigger ring, cleaner charging screen, calmer text

- **Bigger charging circle everywhere.** The charging display ring grows from a fixed 300dp to fit your screen width (about 372dp on a typical phone, capped at 392dp so glow and pixel shift stay on screen), in slow (red), normal/fast (green) and super fast (blue) states alike. The dashboard hero ring is bigger too (118dp to 148dp).
- **Cleaner charging display.** The bottom "Touch to exit / anyone nearby can see" text is gone. Temperature and voltage cards are off by default (details stay in the app); their Show/Hide toggles in settings turn them back on, and a choice you already made is kept. Under the ring you now get one plain line, "Full in about 0h 27m", then watts and mA.
- **Amps vs watts, plain English.** New card at the top of the Charging tab: mA is flow (1,000 mA = 1A), watts is total power (volts × amps), compare watts because fast chargers raise voltage (2A at 5V is 10W, 2A at 9V is 18W), and battery-side readings normally sit below the charger label.
- **Text-heavy screens redesigned, nothing removed.** Long summaries (dashboard insights/charging/apps, verdict, charge time, leaderboard, charging analysis, insights, health, day detail, week/month) start as a short preview with a Show details button; the full text is one tap away. Long explanations (auto colour, timeout, animation/battery cost, shortcuts, pixel shift, notification, widget, spec search, screen-off test) sit behind labelled "About…" buttons. Section breaks split Dashboard, Charging, Insights and History into scannable chunks, and drain tiles are now a bigger 2×2 grid. Every figure and sentence from V14 is still there, only moved behind expand/tap.
- **Settings as two-column icon tiles.** Charging-display look, animation/burn-in and show/hide controls, plus notification format and widget style/metric, are two-column tiles with icons instead of a long button list.
- **Sticky live preview.** On the Settings page a small live preview of the charging display stays pinned above the bottom navigation while you scroll and change settings, updating on every tile/toggle change and once a second with live readings. Tap ✕ to hide it; Preview charging display brings it back. It hides on other pages and does not animate while hidden.

## Privacy

- No internet permission. No account. No tracking. Nothing leaves the phone unless you share an export yourself.
- No wake lock. Inactive when logging is off and the optional charging features are off. One small sample about every minute only after you tap Start or turn on auto logging (off by default), with a visible notification and Stop/Turn off button.
- Permissions: notifications (logging, charging-display and optional live-charging notification), network/Wi-Fi state (log context, no SSID stored), foreground service (user-started logging, user-enabled overlay or live charging notification), boot completed (only if you turn on auto logging or restart-after-reboot, both off by default), usage stats (only for the optional app-usage drain estimate, off by default and not read while off), and overlay only for the optional Overlay charging display (off by default, requested only if you choose it). Torch/camera shortcuts add no permission: torch uses Android torch mode and camera opens the system camera app.
- Honest limits: per-app exact battery use and the wakelock list need ADB/root and are not invented here. High-current screen-off minutes are shown as a proxy, labelled as such. Capacity is an estimate from the charge counter. Some phones do not report current, cycle count or charge counter at all; those fields say unavailable.

## Install and test

1. Download `Sparky-Battery-Detective.apk` from Releases and install it (allow install from your browser/files app if Android asks).
2. Open it, tap **Start Logging**, and allow notifications so the Stop button stays visible.
3. Best test: charge to 100%, unplug, start logging, use the phone normally for a day and include one night unplugged.
4. Optional: turn on auto logging in Settings for a week of evidence, and/or the app-usage drain estimate there (Usage Access explained before granting).
5. Charging test: plug in, open the Charging tab for live mA/watts and sparkline cards, then run the screen-off charge test for 10+ minutes locked.
6. To export, go to **History** and tap **Export / Share Report** in **Share Evidence** at the top, then send the files wherever you want them analysed. The History tab also exports a single day, the last 7 days or the last 30 days.

Updates install over earlier versions and keep your log (same package and signing key). Verify downloads against `SHA256SUMS.txt`.
