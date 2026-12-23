# Security

Sparky Battery Detective has no internet permission, no account and no
tracking. Logs stay on the phone until you tap Export and choose a
destination in the share sheet.

- Never post exported logs publicly without checking them first. They
  contain device model, battery readings and app screen-time names.
- Auto logging is off by default. When you turn it on it records about
  one sample a minute all day, including charging, restarts after
  reboot, and shows an ongoing notification with Turn off. Estimated
  cost about 0.1 to 0.5% battery per day (estimate, not measured). No
  wake lock is held. Turn it off in History/settings or from the
  notification; stopping also turns auto logging off so it cannot
  restart silently.
- The app-usage drain estimate is off by default and needs Usage
  Access. While it is off, usage data is not read at all, even if the
  Android permission was granted earlier. Figures are estimates split
  by screen time, never exact per-app battery use.
- Drain alert, charge-limit alert and weekly summary are off by
  default and are checked only on the logging minute tick.
- Retention (7/30/90 days) deletes older samples from this phone only,
  including the previous log. Export first if you want to keep them.
- Day/week/month exports contain only that period's rows. Check any
  export before sharing; app names and device details may be included.
- Optional charging display is off by default. Overlay mode needs explicit Android overlay permission, shows battery stats to anyone who can see the phone, and does not bypass unlocking. Turn it off if that is not acceptable.
- Optional live charging notification is off by default, shows battery stats in the shade while plugged in, and stops on unplug or Turn off.
- Optional torch/camera charging-display shortcuts are off by default. Torch needs no camera permission and takes no photos. Camera opens the system camera and does not bypass unlocking. Anyone nearby can tap enabled shortcuts.
- Charging-display timeout can stop Overlay or blank Screensaver after a chosen time. Pixel shift still moves the visible display to reduce burn-in risk.
- Verify downloads against `SHA256SUMS.txt` before installing.
- Report security problems through GitHub Issues without posting private
  logs, passwords or personal details.

Signing: release APKs are signed with the author's key. Future updates
must use the same key or Android will require an uninstall first. Never
send a keystore or password through chat, Issues or email.
