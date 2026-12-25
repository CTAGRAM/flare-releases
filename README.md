<p align="center"><img src="logo.png" width="128" alt="Flare"></p>
<h1 align="center">Flare</h1>
<p align="center">Flick a file off your phone and it lands on your computer’s desktop.</p>

Hold your phone next to your computer, press and hold, and the two light up
together. Then press and hold any photo or file on your phone and carry it off
the edge: the computer’s edge lights up as you come near, the card crosses onto
its screen with a ripple and lands on the desktop. Videos, songs, YouTube and
Instagram keep playing on the computer from the same second — and come back
the same way. No account, no cloud, nothing leaves your Wi‑Fi.

## Download

Grab the newest build from the **[Releases](../../releases/latest)** page. That is
the only official place to download Flare: if you got a file from anywhere
else, or its version isn’t listed there, don’t run it.

| Device | File |
| --- | --- |
| **Android** phone | `Flare-<version>-android.apk` |
| **iPhone** | Not available yet. See *iPhone* below. |
| **macOS** (Apple Silicon) | `Flare-<version>-mac-arm64.dmg` |
| **macOS** (Intel) | `Flare-<version>-mac-x64.dmg` |
| **Windows** 10 / 11 (64‑bit) | `Flare-Setup-<version>-win-x64.exe` (installer) or `Flare-Portable-<version>-win-x64.exe` (no install) |
| **Linux** | `Flare-<version>-linux-x86_64.AppImage` or `Flare-<version>-linux-amd64.deb` (Intel/AMD) · `…-arm64.AppImage` / `…-arm64.deb` (ARM) |

## Install

**Android** — open the `.apk` on your phone and allow installing from this
source if asked. Flare asks for nothing but the local network.

**iPhone** — there is no version you can install yet. It has to go through
Apple first; when a TestFlight link is ready, it will be here. (Expo Go no
longer opens other people’s projects on iPhone, so it can’t be used for this.)

**macOS** — open the `.dmg` and drag Flare to Applications. The build is not
notarised with Apple yet, so the first launch is blocked:

- macOS 15 or newer: open Flare once (a dialog says Apple could not verify
  it), click **Done**, then go to **System Settings → Privacy & Security**,
  scroll down to *“Flare” was blocked*, click **Open Anyway** and confirm.
- macOS 14 or older: right‑click Flare → **Open** → **Open**, once.
- Any version, from Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Flare.app
```

If macOS says the app is **“damaged”**, you have a build older than
0.5.1: download the current `.dmg` again (those builds were missing a proper
signature) or run the Terminal command above.

Flare lives in the menu bar (the little phone‑with‑a‑flare icon).

**Windows** — run the installer. The build is not code‑signed yet, so Windows
may stop it:

- **“Windows protected your PC”** (SmartScreen): click **More info → Run
  anyway**.
- **Smart App Control** (some Windows 11 PCs) will probably block it, and
  Windows has no way to allow a single app. The safest choice is to wait for a
  signed build. Flare only runs there with Smart App Control turned off
  (**Windows Security → App & browser control → Smart App Control settings**),
  which lowers protection for the whole PC. An up‑to‑date Windows 11 lets you
  turn it back on.

Flare lives in the system tray.

**Linux** — `chmod +x Flare-*.AppImage && ./Flare-*.AppImage`, or
`sudo dpkg -i Flare-*.deb`. Flare lives in the system tray.

## Use it

1. Open Flare on the computer. Note its name in the window that appears.
2. Open Flare on the phone. It finds the computer by itself:
   **“Hold phone next to <Your Computer>”**. The computer’s screen edges light
   up as the phone comes near.
3. **Press and hold** the white circle. Click **Allow** on the computer. Both
   screens bloom white — you are connected (the phone remembers it).
4. Tap **+** to put photos or files on the shelf.
5. **Press and hold** a file and **carry it toward the computer** — off any
   edge of the phone. The computer’s facing edge lights up, and the card slides
   onto its screen as you push it over. Let go past the edge, or flick it: a
   wave of light rolls across the computer and the file lands where it stops.
   A hard flick sends it further. Pull the card back to cancel.

6. **Videos and songs** — tap one to play it on the phone, then press the card
   and carry it off the edge: it keeps playing on the computer, in a floating
   player, from the same second. Drag that player to the edge of the screen
   (or fling it) and it comes back to the phone where it left off.
7. **YouTube and Instagram** — add a link with **+ → Link or text** (a copied
   link is offered to you when you come back to Flare). Tap the card: the
   video or reel plays live inside Flare. Carry it over and the computer plays
   the same video from the same second: YouTube in a floating player with
   Flare’s controls, Instagram as the real post in a small window you can drag
   around. Drag either off the edge to pull it back to the phone. (Instagram
   may ask you to log in or tap *Continue on web* the first time.)
8. **Other links and text** — Spotify links open in the Spotify app on the
   computer, any other link in its browser, and text lands in its clipboard.

9. **Not on the same Wi‑Fi?** Campus, hotel and office networks often keep
   devices apart. Flare then meets the computer through its relay instead: in
   Flare on the computer, under **Internet**, click **Show code**; on the phone,
   tap **Enter address** and type the six digits. From then on the phone finds
   that computer wherever both have internet, mobile data included. Everything
   through the relay is sealed end to end; the relay only passes frames along
   and stores nothing. Turn it off under **Internet** if you only ever use Wi‑Fi.

Files are saved to **Desktop** by default; change it in Flare’s window on the
computer. There you can also forget phones, pin which screen edge files come in
from (default **Auto**: the edge facing the phone’s carry direction), turn the
screen ripple on or off, and on macOS let Flare put the file’s icon where the
card landed.

On macOS, allow Flare under *System Settings → Privacy & Security → Screen
Recording* for the full ripple (it bends what is on your screen). Flare only
grabs one frame when a card is lifted; it never records.

## Troubleshooting

- **No computer found** — both devices must be on the same Wi‑Fi, and Flare must
  be running on the computer. Some networks (hotels, campuses, guest Wi‑Fi)
  block devices from seeing each other: use the six-digit code from Flare’s
  **Internet** section (step 9 above), or tap **Enter address** and type the
  address shown in Flare on the computer if the network allows it.
- **Windows firewall** asks on first launch: allow Flare on **private** networks.
- **Nothing lands** — the phone shows an error and puts the file back. Connect
  again from the **⋯** menu → *Change computer*.

## Price

Flare is **free for one day** on each computer. After that, one payment of
**$4.99** (via Polar) unlocks that computer forever — lifetime, no subscription: click **Unlock Flare** in
Flare on the computer (or in the menu bar / tray menu), pay, and paste the
license key from your receipt into Flare. One key works on up to 3 computers.

## Privacy

On Wi‑Fi everything goes phone → computer directly. When the relay is on
(the default), the computer keeps one connection to Flare’s relay so phones
can reach it from other networks; what travels through it is encrypted on the
phone with a key only the two devices know, so the relay sees ciphertext and
stores nothing. A phone can only send after you click **Allow** on the
computer, and you can forget it at any time.
