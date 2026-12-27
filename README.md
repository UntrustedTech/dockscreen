<p align="center"><img src="docs/images/logo.svg" width="96" alt=""></p>

<h1 align="center">Dockscreen</h1>

<p align="center">Plug your phone into your computer and its desktop opens in a window. Works with Samsung DeX and other Android desktop modes.</p>

<p align="center"><b>Version 1.0.0</b> · Linux · <a href="https://untrustedtech.dev/dockscreen/">Project page</a> · <a href="https://github.com/UntrustedTech/dockscreen/releases/latest">Download</a> · <a href="LICENSE">Source-available license</a></p>

<p align="center"><img src="docs/images/modes.png" width="720" alt="The home screen: a clock over a wallpaper, a Galaxy S26, four favorite apps and five modes to choose from"></p>

## Modes

| Mode | What you get |
|---|---|
| **Desktop** | Samsung DeX, or the phone's own desktop mode |
| **Mirror** | The phone's screen. Also works on phones without a desktop mode. |
| **Desktop + Mirror** | Both, side by side. Uses more battery. |
| **Game** | One of the phone's games on its own landscape screen, with your controller and up to 120 frames per second |
| **Single App** | One phone app in its own window |

You can run several at once. Pick another mode while the phone is open and answer Yes: each gets its own window.

<p align="center"><img src="docs/images/together.png" width="720" alt="Mirror and Game open together, with the quick controls below"></p>

## More it can do

- A home screen with a clock and your favorite apps and games. **Continue** opens what you had open last time.
- Quick controls on Super+K: volume, the phone's screen, screenshots, recording and disconnect
- Drop a file on the window to send it to the phone. An `.apk` is installed instead.
- Mouse look in Game mode: the mouse turns the camera in games that support a mouse
- Pin a phone app or game to your computer's app menu
- Sound on the computer, the phone or both
- Internet for the phone from your computer, over the same Wi-Fi or a hotspot
- Keep going without the cable: moves to Wi-Fi when you unplug, if you turn it on
- Light, gray and black themes, six accent colors, and three wallpapers or your own picture
- On a laptop, how long the battery will last
- A setup guide that ticks off each step as your phone completes it
- Updates by itself, when no phone is open. Every update is signed, and Settings can turn this off.

No account, ads or trackers. The window app installs nothing on the phone.

<p align="center"><img src="docs/images/settings.png" width="720" alt="Settings: appearance, accent color, wallpaper, battery, phone screen, sound and internet"></p>

## What you need

- **Computer:** Ubuntu 26.04 or Debian 13, 64-bit Intel or AMD
- **Phone:** a Samsung with One UI 8 or newer, or another Android phone with a desktop mode. Mirror works on other Android phones too.
- **Cable:** USB, one that carries data and not only power

A phone with USB-C video output also works through an HDMI capture stick, with nothing to set up on the phone. The mouse and keyboard then connect to the phone.

## Install

1. Download [dockscreen_1.0.0_amd64.deb](https://github.com/UntrustedTech/dockscreen/releases/download/v1.0.0/dockscreen_1.0.0_amd64.deb)
2. In the folder it is in, run `sudo apt install ./dockscreen_1.0.0_amd64.deb`

Then set up the phone, once:

1. Open Settings, About phone, Software information. Tap **Build number** seven times.
2. Go back to Settings, open **Developer options** and turn on **USB debugging**.
3. Plug the phone in and unlock it. Tick **Always allow from this computer** and tap **Allow**. Do this only on a computer you trust.

<p align="center"><img src="docs/images/start.png" width="560" alt="Dockscreen connecting to a phone"></p>

Dockscreen starts when you log in and waits for a phone. When you plug one in, it asks which mode you want. Closing its window stops it completely, including internet for your phone, until you open it from the app menu or log in again.

## Bootable version (Dockscreen OS)

**Test version:** [dockscreen-os_1.0.0_amd64.img.xz](https://github.com/UntrustedTech/dockscreen/releases/download/v1.0.0/dockscreen-os_1.0.0_amd64.img.xz) (553 MB). So far it has only run in a virtual machine, so expect problems on some computers.

Start a computer from a USB stick and it becomes a screen for your phone, and nothing else. Plug in the phone and pick a mode, just like in the app. You don't need Linux, or any other system, on that computer.

- **Computer:** 64-bit Intel or AMD with UEFI, which most have had since about 2012
- **Stick:** 8 GB or more. Writing the image erases it.
- **Write it:** use [balenaEtcher](https://etcher.balena.io) or GNOME Disks ("Restore Disk Image"). There is no need to unpack the file first. Then start the computer from the stick.
- **Try it or keep it:** run it from the stick, or install it from Settings. Installing erases the whole disk you choose.
- **Laptops:** it shows the battery and the time left. The power button at the top offers Sleep, Restart and Shut Down. On battery it goes to sleep after 15 minutes without use.
- **Not in it yet:** Wi-Fi, Bluetooth, and saving screenshots or recordings. For internet on the phone, plug a network cable into the computer. This adds a small app to the phone.
- **Updates:** it doesn't update itself. Write the new image to the stick instead.
- **Keep the stick safe:** it holds the key your phone trusts. To cancel it, open Developer options on the phone and tap Revoke USB debugging authorizations.
- **Licenses:** the `licenses` folder on the stick lists every included package and where to get its source code.

## Keys

| Key | What it does |
|---|---|
| Super+K | Quick controls and other modes |
| F11 or right Ctrl+F | Full screen on and off |
| Right Ctrl+Q | Close the phone's window |
| Right Ctrl | Release the mouse in a game with Mouse look, and take it again |

Alt, Tab and other shortcuts go to the phone, unless your own desktop uses them first. Your desktop asks once whether Dockscreen may use Super+K.

## Good to know

- Protected video, like Netflix, stays black. Some banking apps don't run while USB debugging is on.
- The phone must be unlocked when its desktop opens.
- "Keep going without the cable" uses Android's encrypted wireless debugging. Turn it on only on networks you trust.
- The hotspot needs NetworkManager and a Wi-Fi chip that can run one while it is connected.
- On battery, Dockscreen runs at 30 frames per second to save power. Settings can make it 60.
- To look for updates, Dockscreen asks GitHub for the newest version once a day. It sends nothing about you or your phone, but GitHub sees your IP address.
- Windows and macOS versions are planned.

## Help

Ask on [Discord](https://discord.gg/TWzz7FDmye) or write to support@untrustedtech.dev.

## License

Dockscreen is **source-available, not open source**. The full terms are in [LICENSE](LICENSE). In short:

- You may read the code, and install and use the official releases.
- You may not use the code elsewhere, change it or share copies without written permission.
- Any copy must include the license, name UntrustedTech as the original owner and link to this project.

Only the README and the releases are here for now. The code is not published yet.

## Credits

Dockscreen uses [scrcpy](https://github.com/Genymobile/scrcpy) for video, sound and input, and [gnirehtet](https://github.com/Genymobile/gnirehtet) on the bootable stick. Both are open source under the Apache License 2.0. The package lists every included part and its license in `/usr/share/doc/dockscreen/THIRD-PARTY.md`.

Dockscreen is an independent project. It isn't affiliated with, endorsed by or sponsored by Samsung. Samsung, Samsung DeX and Galaxy are trademarks of Samsung.
