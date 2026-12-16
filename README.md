# UT2004 for iOS: build your own

**Unreal Tournament 2004 on iPhone and iPad.** It runs natively (no emulator), with touch controls made for
the game, a photo camera, bots, and LAN and online play. GitHub builds the app for you, for free, and you can do
it all from your phone. The game itself is free: the app downloads it on its first start.

<p align="center"><img src="docs/screenshots/selfie-face3.jpg" alt="A CAMERA group selfie on CTF-Face3: the player in red armour holds the phone out, seven bots pose behind him in front of a sandstone pyramid under a starry space sky." width="100%"></p>

<p align="center">
<img src="docs/screenshots/selfie-torlan.jpg" alt="A CAMERA group selfie on ONS-Torlan: the player and six red and blue team bots wave and pose on the grass, with palm trees and an Onslaught power node behind them." width="49%">
<img src="docs/screenshots/torlan-goliath.jpg" alt="Third-person view of the player driving a Goliath tank on ONS-Torlan, past a power node and palm trees, with smoke from a nearby fight." width="49%">
<img src="docs/screenshots/deck17-fight-hud.jpg" alt="First-person firefight with the game's HUD on DM-Deck17: bots jump and shoot around a crate block in a large industrial hangar." width="49%">
<img src="docs/screenshots/face3-action-freeze.jpg" alt="An Action Freeze view on CTF-Face3: the camera looks past carved Egyptian columns at the player running up the temple's lit staircase." width="49%">
<img src="docs/screenshots/face3-hud.jpg" alt="First-person view with the game's HUD on CTF-Face3: an assault rifle in hand, facing the pyramid's columned entrance with palm trees and a space sky." width="49%">
<img src="docs/screenshots/face3-oasis.jpg" alt="A scenic view on CTF-Face3: a turquoise oasis pool in the sand below a stone pyramid, palm trees and a glowing blue horizon in space." width="49%">
</p>

<sub>Real screenshots: this port running on a computer with the free game files, so they show the game without the touch buttons. The two group selfies were taken with the port's own CAMERA.</sub>

**[Make it now](#make-it)** · [What you need](#what-you-need) · [Installing](#installing) · [The game files](#the-game-files) · [Playing](#playing)

## Cool features

- **Native, not emulated:** UT2004's own engine, rebuilt for iPhone, drawing through Metal.
- **60 frames a second**, or 120 on a ProMotion screen. **PERF** in the settings has three steps for cooler
  phones and older iPhones.
- **Full screen**, with the HUD kept clear of the rounded corners, the notch or Dynamic Island and the home bar.
- **Touch controls made for the game:** a stick appears under your left thumb, drag anywhere else to look, FIRE
  and ALT FIRE, JUMP, CROUCH, USE, and DODGE (a dodge the way the stick points). Gyro aiming if you like it.
- **Weapon wheel:** slide on the weapon button to pick a weapon by its picture.
- **Taunts:** a TAUNT wheel with your character striking each taunt's pose, and a VOICE wheel of your
  character's voice lines.
- **Photo camera:** photos, bursts, group selfies with the bots (with a flash in dark maps), Action Freeze (stop
  the match and fly the camera round it) and a cinematic burst. Photos go to your Photos app.
- **A cheat:** hold CHEAT for god mode and every weapon (offline matches); tap it for a menu of UT2004's own
  cheats: fly, ghost, slow motion, freeze the bots, big jump, win the match.
- **Playing with others:** play over your Wi-Fi with friends, or join internet servers. It talks to the same
  servers as the PC game.
- **Controllers:** game controllers work; the touch buttons hide while you use one.

## Thanks

This only exists thanks to other people's hard work:

- **[K-Adam](https://github.com/K-Adam)**, who made **[UT2004 Modernized](https://github.com/K-Adam/UT2004)**:
  UT2004 brought to modern systems (Windows, Linux, Android and the web), with SDL, OpenGL ES and new physics.
  The iPhone version is built on it, and the app's ten-map download comes from its server. Thank you!
- **[OldUnreal](https://www.oldunreal.com)**, who keep the classic Unreal games alive and, with Epic's permission,
  made UT2004 free to download again in 2026, with its first official patch in over 20 years (3374).
- **The [Internet Archive](https://archive.org/details/ut2004-3369)**, which hosts the free game download.
- **Epic Games and Digital Extremes**, for making Unreal Tournament 2004.
- The [SDL](https://www.libsdl.org), [ANGLE](https://chromium.googlesource.com/angle/angle),
  [OpenAL Soft](https://openal-soft.org) and [Bullet](https://github.com/bulletphysics/bullet3) projects.

## Sorry about the bugs

This is an unofficial fan project and the iPhone version is new, so please expect bugs: it may crash, draw
something wrong or run slowly in places. Playing with others is the least tested part, and may not work well
yet (an iPhone can host a game over Wi-Fi, but not a dedicated server). Sorry about that. If something goes
wrong, please [open an issue](https://github.com/sithewok13-dev/ut2004-builder/issues) and say what you were
doing.

## What you need

- A free [GitHub account](https://github.com/signup).
- An iPhone or iPad with **iOS 18** or newer.
- A way to install apps from outside the App Store (see [Installing](#installing)).
- Room on your phone: a few GB for the app and the ten-map set, or about **13 GB** free while the full game
  unpacks.

You don't need to own the game: UT2004 is a free download now.

## Make it

1. **Make your copy of this page.** Tap the green **Use this template** button at the top, then **Create a new
   repository**. Any name; choose **Public** (nothing of the game goes in it, and public copies get GitHub's Mac
   time for free), then **Create repository**.
   *Don't see the button? In Safari, tap **aA > Request Desktop Website**.*
2. **Build.** In your copy: **Actions** > **Build UT2004 for iPhone** > **Run workflow**, then the green
   **Run workflow**. Leave the box as it is. The first build takes up to about an hour, as it makes some big
   parts once; later ones are much quicker. You can close the page. A green tick means done.
3. **Get the app.** On your copy's front page, scroll to **Releases**, tap **UT2004 app**, then **UT2004.ipa**,
   and install it (see below).
4. **Play.** Open the app and choose where the game files come from (see [The game files](#the-game-files)).

## Installing

| | Cost | Computer? |
|---|---|---|
| **[SideStore](https://sidestore.io)** | Free (your Apple ID) | Once, to set it up. After that, open SideStore and tap **Refresh All** at least once a week: if you go past 7 days, SideStore and your apps expire and you'll need the computer again. |
| **[Signulous](https://www.signulous.com)** or **[UDID Registrations](https://www.udidregistrations.com)** | About $20 a year | No. Upload the IPA to their site and install from there. |
| **[Feather](https://github.com/khcrysalis/Feather)** | Your own [Apple Developer account](https://developer.apple.com/programs/) ($99 a year), or a signing service's certificate | No |

<details>
<summary>More options and details</summary>

- **[AltStore](https://altstore.io)** and **Sideloadly** are free too, but need a computer every week or every
  install.
- Signing services are third parties, not part of this project. Apple sometimes revokes their certificates; the
  app then won't open until the service re-signs it.

</details>

## The game files

The first time you open the app, it asks where the game comes from:

- **Ten maps** (a 1 GB download): a quick way to start, from UT2004 Modernized's server.
- **Full game** (a 3.8 GB download; it needs about 13 GB free while it unpacks): the whole game from the
  [Internet Archive](https://archive.org/details/ut2004-3369), where it's free with Epic's permission.
- **Use files I copied in:** if you already have UT2004 (from the Internet Archive, OldUnreal's installer or an
  old disc), copy its folder (the one with *Maps* and *Textures* in it), or a .zip, .tar or .tar.xz of it, into
  **Files > On My iPhone > UT2004**, then tap this. A computer can copy it there through Finder too.

Use Wi-Fi for the downloads. Your settings and the game files stay in *Files > On My iPhone > UT2004*.

## Updating

In your copy: **Actions** > **Build UT2004 for iPhone** > **Run workflow**, then install the new UT2004.ipa the
same way. Your game files and settings stay. When this page gets a newer version of the port, make a new copy
of it (step 1 of [Make it](#make-it)) and build there.

## Playing

- **Move:** a stick appears under your left thumb. **Look:** drag on the right side.
- **FIRE**, **ALT FIRE**, **JUMP**, **CROUCH** and **USE** at the bottom right; slide on the weapon button for the
  weapon wheel.
- **MENU** (top right): tap for the game's menu; hold for the settings tray (look speed, gyro, FPS, PERF, HUD,
  BUTTONS, CAMERA, CHEAT, DODGE, TAUNT and VOICE). The build number shows under the open tray.
- Phone warm, or the game slow? Turn **PERF** up in the tray.

## Good to know

- This builder holds no game and no engine code: each build fetches the port's public source
  ([sithewok13-dev/UT2004](https://github.com/sithewok13-dev/UT2004), based on UT2004 Modernized) and builds it
  in your own copy.
- Public copies build for free. A private copy uses your monthly free minutes, and Mac minutes count ten times,
  so a private copy may run out.

The iPhone version, its touch controls and this template are by
[sithewok13-dev](https://github.com/sithewok13-dev/UT2004).

Unreal and Unreal Tournament are trademarks of Epic Games, Inc. This is an unofficial fan project, not affiliated
with or endorsed by Epic Games, Digital Extremes or OldUnreal.
