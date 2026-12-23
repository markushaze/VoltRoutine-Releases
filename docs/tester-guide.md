# VoltRoutine Beta 20 — Tester Guide & Shizuku-Next Setup

**Offline battery and routine controls for Samsung Galaxy phones — presented as a DJ
console.** VoltRoutine's heart is a 3D mixer console: spinning decks, faders and knobs that
follow your finger and settle into place on release, and a forecast ring where the white
line is the moment you're viewing and the amber pointer marks your **VoltCue** deadline.
Unavailable faders show **Locked**.

Under the console it watches over your battery, your Modes & Routines and your charging:

- **Charge Guard** pauses fast charging when the battery gets hot and restores it when cooled.
- The **battery forecast** previews the next 3 hours; **VoltCue** plans backwards from a deadline.
- **Routines** get explained and fixed: exact failure reasons, plus a Doze exemption so
  time-based routines fire on time.
- The **AI battery saver** learns your rhythm on-device; the **performance enhancer**
  switches profiles, up to a CPU boost for games.

Everything happens on your phone. No account, no analytics, no ads. The app has no internet
permission, so it *can't* send anything anywhere.

> **Beta 20 is an experimental pre-release.** Phone testing is still pending, so expect
> rough edges — that's exactly what testers are for. Install it over Beta 19 (or any signed
> earlier build) to keep your settings, History and AI learning. Never uninstall first:
> uninstalling deletes all local data.

**Requirements:** Android 12 or newer, arm64 phone, designed for Samsung Galaxy with One UI.
APK size ≈ 4.3 MB.

## 1. Download

1. **VoltRoutine Beta 20 (release page):**
   https://github.com/markushaze/VoltRoutine-Releases/releases/tag/v3.0.0-beta20 — under **Assets**,
   tap `VoltRoutine-3.0.0-beta20.apk`.
2. **Direct APK link** (same file):
   https://github.com/markushaze/VoltRoutine-Releases/releases/download/v3.0.0-beta20/VoltRoutine-3.0.0-beta20.apk
3. **Shizuku-Next** (for the full feature set, see §2):
   https://github.com/rushiranpise/Shizuku-Next/releases/latest — asset `shizuku-next.apk`.

**Check a download (optional):** the release page lists the APK's SHA-256:
`4bc4752fc6d20e3e15eae0cd04bb09ba6a01bb5b36b6c308eb1d775f85882718`.
The `.apk.sha256` file next to the APK lets a computer verify it with `sha256sum -c`.

## 2. Do I need Shizuku? What it unlocks

**No — but it unlocks the good stuff.** Android normally stops apps from changing system
settings. Shizuku (or Shizuku-Next) is a small, well-known helper that lets VoltRoutine use
advanced Android controls *without root*. You can do the whole setup on the phone, over
Wi-Fi, with no computer.

| Without Shizuku | With Shizuku connected |
| --- | --- |
| View live battery readings (level, watts, temperature, voltage), battery History and the event log. | Everything on the left, plus: **Always-on watch** (Wi-Fi scanning, Location and battery-saver monitoring with optional automatic recovery), **Modes & Routines insight** (failed-action reasons, execution log, Doze exemption), **Battery optimizer** (forced Doze, screen-off power/data saving, wake-up report, background app cooling), **Auto profile & AI 2** (Saver / Balanced / Performance switching with on-device learning and a 3-hour forecast), **Charge Guard**, and **VoltCue** deadline planning. |

Every VoltRoutine feature starts **switched off**. Connecting Shizuku changes nothing by
itself — you turn on only what you want. Alternative without Shizuku: VoltRoutine's
**Settings → Access** screen shows an `adb` command you can run once from a computer instead.

**Already running standard Shizuku?** Keep it if it works. Shizuku and Shizuku-Next share an
Android package and cannot be installed side by side. In Beta 20, **Get Shizuku** opens the
standard Google Play version — use the GitHub link above for Shizuku-Next.

## 3. Install the apps

1. Open the VoltRoutine Beta 20 release (§1) and tap `VoltRoutine-3.0.0-beta20.apk` under **Assets**.
2. Open the downloaded file and tap **Install** or **Update**. Keep the existing app installed
   to preserve settings and History. Open VoltRoutine once.
3. Open the Shizuku-Next release, tap `shizuku-next.apk` under **Assets**, then open it and
   tap **Install**.

If Android asks, allow the browser or file manager you used to install these apps
("Install unknown apps"). Turn that permission back off when you're finished. Only ever
install APKs from links you trust — for VoltRoutine, that's this GitHub repository only.

## 4. Prepare your phone

1. Join a trusted Wi-Fi network. Wireless debugging should only ever be used on a network you trust.
2. In **Settings**, open **About phone → Software information**.
3. Tap **Build number** seven times. Confirm your screen lock if asked. Skip this if
   Developer options is already visible.
4. Return to the main **Settings** screen. Open **Developer options** near the bottom.
   Turn on **USB debugging** and **Wireless debugging**.

On non-Samsung phones the menu names are similar — look for "Build number" under About
phone, and "Wireless debugging" inside Developer options.

## 5. Pair and start Shizuku-Next

1. In **Shizuku-Next**, choose **Wireless debugging** and **Pairing**. Allow notifications
   so you can enter the code.
2. In **Developer options**, tap the **Wireless debugging** row to open it. Tap
   **Pair device with pairing code**.
3. Leave the code window open. Swipe down, expand the **Shizuku-Next** notification and
   enter the six digits there. Keep the code private — and use split screen to keep the
   pairing dialog visible if the notification route is fiddly.
4. Return to Shizuku-Next and tap **Start** if needed. Wait until the service says it is running.

Pairing codes expire quickly and change every time — if one fails, generate a fresh code
and try again. You usually only pair once per phone. If your version asks for a port as
well, use the port shown in the pairing dialog.

## 6. Connect VoltRoutine

1. Open **VoltRoutine → Now**. Tap the **Settings gear** and find **Access**.
2. Tap **Check connection**. If you see **Allow VoltRoutine in Shizuku**, tap it. Verify the
   request names **VoltRoutine**, then allow it. This gives VoltRoutine access to advanced
   Android controls.
3. Return to **Access** and tap **Check connection** again.

> **Connected · Permission granted**
>
> You're done. Return to **Now** to see your battery level. Open **Details** to check that
> Shizuku says **Ready**. Now explore — remember, every feature starts off; enable them one
> at a time and watch the History log to see what VoltRoutine does.

## 7. Optional: "Run Shizuku setup" — read this first

**You can stop once connected.** **Run Shizuku setup** inside VoltRoutine is a separate,
optional one-tap action. If you confirm it, VoltRoutine:

- requests permission to change secure settings,
- removes its own battery and background restrictions (so One UI doesn't put it to sleep), and
- sets the main system log buffer to 8 MiB (more room for the History/diagnostics data).

Disconnecting Shizuku does **not** undo those changes. The **What setup changed** screen
shows the current values so you can see exactly what was touched and change values back in
Android settings. With Shizuku-Next you can skip the computer command the app mentions.
If you're unsure, skip setup — VoltRoutine works without it, and you can run it later.

## 8. After a phone restart

Shizuku does not survive a reboot — that's normal, and it's a safety property, not a bug.
After a restart:

1. Rejoin your trusted Wi-Fi.
2. Check **Wireless debugging** is still on in Developer options.
3. Open Shizuku-Next and tap **Start**. You usually do **not** need to pair again.
4. In VoltRoutine, tap **Check connection** (Settings → Access).

## 9. Updating VoltRoutine

- **Install over, never uninstall first.** An update with the same signing key and a higher
  version keeps your settings, History and AI learning. Uninstalling deletes them.
- **In the app:** Settings → About → **Check for updates** opens the GitHub Releases page.
  VoltRoutine never checks by itself (it has no internet permission).
- **Automatically with [Obtainium](https://github.com/ImranR98/Obtainium):** Add app → paste
  `https://github.com/markushaze/VoltRoutine` → Add. Keep "Include prereleases" off if you
  only want stable releases; turn it on if you want betas like this one.
- **Closed test group alternative:** builds can also be delivered through Firebase App
  Distribution to invited testers by email — see [DISTRIBUTION.md](DISTRIBUTION.md).

## 10. If you get stuck

- **No pairing notification?** Allow notifications for Shizuku-Next. Start pairing again and
  use the new code.
- **Pairing code rejected?** Codes are single-use and short-lived. Close the dialog, generate
  a new code, and enter it promptly.
- **Manager not found?** Open the installed manager once. Make sure both apps are in the same
  Android profile (not split between Personal and Work profiles).
- **No connection after a restart?** See §8 — restart the Shizuku service, then Check connection.
- **Registration failed?** Tap **Retry connection**. If it persists, restart the Shizuku
  service and check again.
- **Permission denied?** Open Shizuku-Next's list of authorized apps, allow VoltRoutine, then
  check the connection again.
- **Wireless debugging keeps turning off?** Some Galaxy battery settings switch it off —
  reconnect to trusted Wi-Fi and toggle it back on in Developer options, then Start
  Shizuku-Next again.
- **Features show Locked / unavailable?** Those controls need a live Shizuku connection —
  complete §5–§6 first.

## 11. Report bugs & ideas — testers, this is the job!

- **GitHub Issues:** https://github.com/markushaze/VoltRoutine-Releases/issues/new — there's a form
  for bugs and one for ideas.
- **In the app:** Settings → About → **Report a bug** copies the version details (VoltRoutine,
  Android, phone model, Shizuku state) for you to paste into the report.
- **Especially wanted for Beta 20:** small shadow differences while the console moves, and
  the value bubble clipping in narrow windows or with large text.
- Please leave out app names, Wi-Fi names and anything personal — VoltRoutine itself never
  writes those to the system log, and your report shouldn't either.

> **Privacy, in one line:** nothing leaves your phone. No internet permission, no accounts,
> no analytics, no ads — and every feature starts switched off, so you stay in control.
>
> VoltRoutine is free. If it saves your battery, you can buy the developer a coffee on
> [Ko-fi](https://ko-fi.com/markushaze). Thank you!
