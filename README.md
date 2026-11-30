# LAN Remote
Open this folder in Android Studio -> Run (or Build > Build APK) -> install on both devices.

Host: start host, set PIN. Controller: pick host from list (or type IP) + PIN.

## Native mouse + keyboard and permanent permissions (ADB)
On the host device: enable USB debugging, connect to the PC, run `adb_setup.bat` (Windows) or `./adb_setup.sh` (Mac/Linux).
- Grants WRITE_SECURE_SETTINGS + notification access and exempts the app from battery optimisation. The app then keeps
  Accessibility and notification access switched on by itself (also after reboot).
- Starts `InputServer` with shell privileges. It injects real mouse and keyboard events (system pointer, hover, scroll wheel,
  hardware key events) – the host behaves as if a physical mouse/keyboard were attached. Re-run the script after a reboot.
- If the server is not running, the app falls back to the Accessibility-based pointer/keyboard.
Manual alternative for permissions only: `adb shell pm grant com.example.lanremote android.permission.WRITE_SECURE_SETTINGS`.

## In-app setup guide (serial, no PC)
Open the app -> **Setup guide**. It is a 7-step wizard (progress bar, Back/Next, live status, copy buttons):
1. Install Termux (F-Droid/GitHub) + `pkg install android-tools`.
2. Allow other apps to use Termux: `allow-external-apps = true` command (then restart Termux), the **Run commands in Termux** permission button (plus a shortcut to the app's permission page if it was denied before), and a **Test Termux link** button that shows Termux's real answer.
3. Turn on Wireless debugging (status shown).
4. Pair once: **Detect pairing port** reads the port from the open pairing dialog, then run the shown `adb pair` command in Termux.
5. **One tap - Run setup script**: the app finds the wireless-debugging port (mDNS), asks Termux to run `assets/lanremote_setup.sh` (also available as `termux_setup.sh <port>`), which connects, grants WRITE_SECURE_SETTINGS (so the app switches Accessibility + notification access on by itself), starts the native mouse/keyboard server and opens the app. Termux's output is shown in the guide. After the first success it repeats automatically whenever the host runs (also after reboot, while Wireless debugging is on).
6. **Other apps (optional)**: lets Tasker / MacroDroid / Automate etc. run scripts in Termux: `allow-external-apps = true`, the "Run commands in Termux environment" permission for the other app, an example script, the `com.termux.RUN_COMMAND` intent (package, class, action, extras) and an `am startservice` test command.
7. Finished: live status + troubleshooting.

### UX update (v8)
- Setup guide: live **checklist** on every step (tap a row to jump), opens at the first missing step, status rows use ✔/✖ icons (not colour alone), setup shows a step-by-step progress list, rarely needed parts (manual pairing, port by hand, Termux details) are collapsed, Copy button confirms with "Copied ✔", plain-language labels.
- **Pair with a notification**: no split-screen. Tap the button, open the pairing dialog, pull down the shade and type the 6-digit code into the LAN Remote notification; the app finds the port itself and shows the result in the notification.
- Host screen: one-line summary at the top (Ready / Needs setup / Not hosting); brighter secondary text for readability.
- Touchpad: light haptic tick on click / right click, stronger on press-and-hold; the gesture list opens once on first use; larger "?" button.

### Taps & auto-click (controller Settings, v10)
Games ignore the normal "mouse click" the native server sends. New settings under **TAPS & AUTO-CLICK**: **Tap method** (Mouse click / **Touch tap** = real finger events from the native server, also used for press-and-hold and drag / Accessibility tap), **Tap duration**, and **Auto-click** with an interval slider (repeats a tap at the pointer until switched off; stops when you disconnect). The native server is now protocol v6: it updates itself the next time you start it (setup guide step 5 or "Start native server now").

### Wireless adb pairing (when needed)
Pairing is only needed once (or again after clearing Termux data / reinstalling Termux). In step 4 open *Wireless debugging → Pair device with pairing code*, tap **Detect pairing port**, type the 6-digit code and tap **Pair now**: the app runs `adb pair` in Termux for you (the manual `adb pair IP:PORT` command is still shown). If the setup script finds Termux unpaired, the guide (step 5) and the Host screen show a **Pairing needed** notice with a button that jumps straight to the pairing step.

## Connection reliability (v4)
- **Controller keeps its devices**: every host you connect to is saved (name, IP, pairing code) under *Saved devices* (tap to connect, ✕ to forget). If a saved host got a new IP (DHCP) it is found again by name.
- **Minimise-proof**: the connection lives in a process-wide `Session` plus a foreground `ControllerService` (notification with *Disconnect*, Wi-Fi lock). The client reconnects by itself when the link drops (Wi-Fi nap, host restart) and the remote screen shows "Reconnecting...". If Android still kills the app, it silently reconnects to the last host on next launch. Back minimises instead of disconnecting; **Disconnect** ends the session.
- **Stop host really stops**: the service now closes the listening socket AND every connected controller, unregisters mDNS, releases the Wi-Fi lock and frees the mouse button. The button reflects the real state, the notification has a *Stop* action, the host shows how many controllers are connected, and the pairing code is remembered between runs so saved devices keep working.

## Touchpad gestures
1 finger: move, tap = click, double-tap = double click, tap then touch-and-drag = drag/select, **hold still = press-and-hold the left button like a real mouse** (long-press on the host; keep moving = drag; lift = release).
2 fingers: drag = scroll (vertical + horizontal, with momentum), pinch = zoom, **tap = right click**.
3 fingers: swipe up = Recents, down = Home, left = Back, right = App drawer (short swipe, ~1 cm, is enough).
4 fingers: swipe down = Notifications, up = Quick settings, left = Back, right = Recents.
"Natural/Classic" under the pad flips the scroll direction; "?" shows this list in the app.
With the native server running, all of these (including pinch zoom, notifications and quick settings) go through it; without it they fall back to Accessibility.

## Controller screen
- Always full screen (status + navigation bars hidden; swipe from the edge to peek). Landscape uses the whole screen:
  touchpad on the left, status + media card (stretches to the full height) + text input on the right.
- Media card: previous / -10 s / play-pause / +10 s / next, seek bar and a volume bar. The expand button opens a full-bleed
  cover-art view (no frame or borders).
- **Skip ad**: while an ad runs on the host (YouTube etc., found through the Accessibility service) a "Skip ad" pill appears;
  it is greyed out ("Ad playing...") until the host shows its Skip button, then tapping it presses that button.
- Smooth cursor: moves are merged on the controller, TCP_NODELAY on both ends, the overlay pointer eases towards its target
  every frame and the native input server injects movement in 8 ms steps.

## Typing, backspace, brightness, ad skipping (latest changes)
- **Live typing**: the input box now behaves like a keyboard of the host. Every character you type (and every deletion) appears
  immediately in the focused field on the host; "LIVE" next to the box switches back to the old type-then-send mode.
  ➤ = Enter (and clears the box). Backspace with an empty box still deletes on the host.
- **Backspace**: hold the ⌫ button to keep deleting (accelerates). Deleting and typing now happen **at the caret** of the host
  field (with the native server through real DEL key events, with Accessibility through the field's selection), not at the end.
- **Media full screen**: drag up/down on the **left half** = host brightness, on the **right half** = host volume (level bar shown).
  Brightness needs either the native server running or WRITE_SETTINGS (adb_setup grants it; or Host screen > Allow brightness control).
- **Skip ad** now scans every on-screen app window and recognises skip buttons of YouTube / YouTube Music, Hotstar, JioCinema,
  SonyLIV, ZEE5, Prime Video, Disney+, Hulu, Peacock, Paramount+, Max, Tubi, Pluto, Twitch, Dailymotion, Vimeo, MX Player,
  Facebook/Instagram/TikTok, Spotify, Pandora, SoundCloud, Deezer, JioSaavn, Gaana, Wynk and more, and inside Chrome, Firefox,
  Edge, Brave, Opera, Samsung Internet, Vivaldi, DuckDuckGo, Kiwi, UC, Yandex, Mi Browser (web pages such as m.youtube.com).
  Ads that the service itself makes unskippable (e.g. Spotify free audio ads) only show "Ad playing...".

## Video full screen + keyboard (v3)
- **⛶ Video** button (media card and media full screen): toggles full screen of the video on the host. It presses the player's
  own full-screen button (YouTube, Hotstar, Prime, Spotify video, ExoPlayer apps, web players in Chrome/Firefox/Edge/Brave/...). If
  the button is hidden it taps the video once to show the controls, and on the YouTube app falls back to the swipe-up gesture.
- **Typing pipeline**: edits are merged for 25 ms into one packet (delete N, then insert text), so fast typing and held keys
  cost one message instead of dozens; Enter/other keys always flush pending text first, so order is guaranteed.
- **Keyboard keys**: while the input box is focused a key row appears: Esc, Tab, arrows, Home, End, Del. Hold = repeat.

## Shortcuts drawer (left side)
Tap **☰ Shortcuts** (top left of the controller) or swipe in from the left edge. Tap a tile to run it ON THE HOST, long-press to edit,
delete or reorder, **+ Add** to create one. Types: **App** (pick from the host's installed apps, or type a package name), **Website**
(opens the address in the host's browser), **Text** (types it, optionally + Enter), **System** (Home, Back, Recents, Notifications, Quick
settings, App drawer, Screenshot, Lock, Power menu) and **Media** (play/pause, next, previous, mute). They are stored on the controller.
App/website launching from the background is done by the native server (re-run adb_setup once; it also grants the overlay permission
Android requires for that), otherwise by the app itself when "Display over other apps" is allowed.

## After updating the app
Re-install on both devices, then **re-run adb_setup / "Start native server"** (the native server keeps running the old code until
restarted). If Skip ad is not detected, switch the Accessibility service off and on once (its flags changed).
Some phones (Xiaomi/HyperOS, OPPO, Samsung) have their own 3-finger system gestures; turn them off in system settings if they cancel touches.

## v1.2 additions
- **App icons**: the host sends each app's icon with the app list; the app picker shows them and app shortcuts keep the real icon (older shortcuts get theirs automatically).
- **Left drawer -> Settings**: pointer speed, swipe/scroll sensitivity, scroll direction (Natural / Classic), media background opacity + blur, host options (auto ad skip, keyboard pop-up).
- **Host keyboard stays hidden** while a controller types (Accessibility soft-keyboard mode), unless "Allow keyboard pop-up" is switched on (Settings drawer or Host screen). It is restored when the host stops.
- **Automatic ad skipping on the host**: every ~0.9 s the host looks for a "Skip ad" button in YouTube, browsers and streaming apps and presses it by itself (switch in Settings / Host screen).
- **Video full screen**: finds the button by id and label (many languages); otherwise taps the real player surface to wake the controls (twice if needed), then falls back to the YouTube swipe gesture.
- **Full-screen media**: double-tap left/right half = back/forward 10 s; playback-speed menu (0.5x-3x; needs a player that accepts speed changes, Android 10+); background opacity/blur from Settings.
- **Typing**: delete + insert is applied as ONE edit on the host and Accessibility edits keep their order (fixes garbled Bangla from Gboard). In live mode the Send button is replaced by a sticky **Ctrl** key (Ctrl+A/C/V/X...). Restart the native server once so it understands Ctrl.

### Everything through the native server (v7)
When the native server runs, the app now sends **all** input through it: pointer, clicks, drag, scroll, keys, Ctrl combos, **pinch zoom** (real two-finger touch), **notifications, quick settings, lock, screenshot, power menu and app drawer**, brightness, app launch and URLs. Accessibility is used only for what the shell cannot do: typing non-ASCII text (Bangla, emoji...), Skip ad, video full screen and the overlay cursor. If the server is not running, everything falls back to Accessibility as before. The server is now protocol v7 and updates itself the next time you start it (setup guide step 5).

### Live pinch + smoother gestures (v8)
- **Pinch works like a laptop touchpad**: the native server keeps two virtual fingers on the host screen and moves them with your two fingers *as you move*, then lifts them the moment you let go. The controller sends the absolute scale (finger distance now / at start), so nothing drifts or gets lost. Works in drawing / note apps (Notewise etc.). Fingers are stacked vertically around the pointer.
- Scroll and pinch packets are merged on the controller like pointer moves (no queue of tiny packets), two-finger gestures are recognised faster (settle 50 ms, lower slop), and the Accessibility fallback follows the same live scale.
- Native server is protocol v8: it updates itself the next time you start it (setup guide step 5 / "Start native server now").

### Auto-clicker pointer + ▶/⏸ button (v9)
- **Top-left corner of the touchpad** now has two round buttons: **▶ / ⏸** starts and stops auto-click, **⌖** adds the auto-clicker pointer (first tap) and then switches between *moving the pointer with the touchpad* and the normal mouse.
- The **auto-clicker pointer** is a separate orange crosshair drawn on the controlled device. Auto-click taps **at that marker only** — the mouse cursor is never moved or used. While ⌖ mode is on, one-finger drags move the marker and taps do not click.
- Taps at the marker are real finger taps from the native server (new protocol v9: `tapat`), or an Accessibility gesture when the server is not running. Tap duration and interval stay in Settings → Taps & auto-click, where you can also add / remove the pointer.
- Button state mirrors the host, so it stays right after a reconnect. The server updates itself the next time you start it (setup guide step 5 / "Start native server now").

### Pointer stays smooth on a busy screen (screen translation, animations)
- The background "Skip ad" scanner no longer competes with the pointer: it runs at background priority, stays away for 1.5 s after any pointer / controller input, measures how long a scan takes and waits ~8× that (up to 10 s) before the next one, and no longer reacts to every content-change event (live translation and animations fire them constantly; the 1.2 s timer still finds skip buttons). The screen size is cached instead of being requested from the system on every pointer update.
- If a very heavy screen still lags, switch off Settings -> "Skip ads automatically": that removes all background scanning.
- **Re-enable the LAN Remote Accessibility service once** (or reinstall the app) so Android picks up the smaller event list.

### More accurate pinch
- **Detection**: scroll vs. pinch is decided from the two fingers' own directions (apart / together = pinch, same way = scroll) plus distance change vs. centroid movement, so a pinch with one finger anchored and a slightly uneven scroll are both recognised correctly. The scale is lightly smoothed, the exact final scale is sent when you lift, and if a finger leaves or arrives the host pinch is closed at once and measured again from the new finger set (no jump).
- **Host**: when the two virtual fingers run out of room on the host screen, they lift, re-grip in the middle and continue, so you can zoom in or out as far as you like in one gesture.
