<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./Swarm-color.png">
    <img src="./Swarm-berry.png" width="130" alt="NoxKinetics">
  </picture>
</p>

<h1 align="center">NoxKinetics for Windows</h1>
<p align="center">Interactive live wallpapers by <strong>QiMera’s Lab</strong></p>
<p align="center">
  <strong><a href="https://github.com/qimeraslab/NoxKinetics/releases/latest">Download for Windows</a></strong>
  &nbsp; · &nbsp; <a href="https://noxkinetics.pages.dev/wallpapers/">Wallpaper gallery</a>
  &nbsp; · &nbsp; <a href="https://github.com/qimeraslab/NoxKinetics/releases">Release history</a>
</p>

Move your pointer through **Thistle** and watch the dots scatter behind your desktop icons. Pull away and they settle back into place.

The Windows player is free. Thistle comes with it and works offline without an account. Import your own artwork or explore the gallery for more free designs and optional paid wallpapers.

<p align="center">
  <img src="./echinacea.gif" width="720" alt="Echinacea, an animated flower from the NoxKinetics wallpaper gallery">
  <br><em>Echinacea</em> · <a href="https://noxkinetics.pages.dev/wallpapers/?art=echinacea&amp;edition=desktop">View in the gallery</a>
</p>

## Why I made this

This is really an extension of a previous project for an animation studio (this thing -> [motesmith](https://motesmith.pages.dev/)).

I realized I wanted to be able to do more with what I was creating there... so I made a live wallpaper app that would work directly with the procedural effects it produces.

You can also bring your own images, GIFs and video loops into NoxKinetics. I wanted people to be able to use whatever they already had lying around, without being limited to the gallery or needing to use motesmith.

If you’re curious about the dots, you can play with Nano-dust and grab the project files on [motesmith’s GitHub page](https://github.com/qimeraslab/motesmith).

## Pick a download

Open the [latest release](https://github.com/qimeraslab/NoxKinetics/releases/latest) and look under **Assets**. Both editions run on x64 PCs with Windows 11 or Windows 10 22H2.

| Choose | How to start |
| --- | --- |
| **Setup** · recommended | Open the file starting with `NoxKinetics-Setup`. Choose **Install** for a new copy or **Update** for an existing installation. |
| **Portable ZIP** | Extract the entire `NoxKinetics-Windows` ZIP into an empty folder. Open `NoxKinetics\NoxKinetics.exe`. Keep the folder together. |

GitHub’s **Source code** archives contain this guide and its images. The player is in the two downloads above. The application source code is private.

Both editions use the **.NET 10 Desktop Runtime (x64)** and **Microsoft Edge WebView2 Evergreen Runtime**. Setup offers to get missing components from Microsoft. For portable use, install those components first.

### Check your download

The Windows files are unsigned, so Windows may show an unfamiliar publisher warning. Compare your download with the matching entry in `SHA256SUMS.txt` under **Assets**. The [official Windows page](https://noxkinetics.pages.dev/windows/) also lists the installer checksum.

<details>
<summary>How to check a file in PowerShell</summary>

Open the folder containing the download. Right-click an empty space and choose **Open in Terminal**. In PowerShell, run the command for your file. Replace the example filename if you have a different version.

```powershell
Get-FileHash -Algorithm SHA256 ".\NoxKinetics-Setup-0.6.9-x64.exe"
Get-FileHash -Algorithm SHA256 ".\NoxKinetics-Windows-0.6.9.zip"
```

Compare the full hash with the one for the same filename. Matching values confirm that the file matches the published copy. If they differ, leave it unopened and report the mismatch.

</details>

## Try your first wallpaper

1. Open **Wallpapers** and select **Thistle**. Move the pointer through the preview.
2. Choose a display and adjust the framing. For multiple screens, **Displays** lets you choose different artwork for each screen, mirror one piece, or span a single scene.
3. Choose **Apply wallpaper**. Move your pointer over a clear area of the desktop.

Use **Performance** to slow the motion, limit the frame rate or pause playback when another window covers the desktop. To try something of your own, use **Import** for a still image, GIF, silent video loop or `.mote-wallpaper` file.

<p align="center">
  <img src="./NoxKinetics-home.png" width="49%" alt="Thistle in the NoxKinetics wallpaper preview">
  <img src="./NoxKinetics-light.png" width="49%" alt="Loess and the collection in the light theme">
  <img src="./NoxKinetics-displays.png" width="49%" alt="Independent wallpaper settings on two displays">
  <img src="./NoxKinetics-performance.png" width="49%" alt="Motion speed, frame limit and automatic pause options">
</p>

## Updates and help

Before updating, choose **Exit** from the NoxKinetics tray menu. For a portable copy, back up the entire folder, including `Data` and any separate collection, before changing versions.

[Report a problem](https://github.com/qimeraslab/NoxKinetics/issues/new) with the version shown in **Help**, your Windows version, what you tried and what happened. Reports are public. Keep purchase details, recovery codes and personal information out of reports and screenshots.

[Official site](https://noxkinetics.pages.dev/) · [itch.io](https://qimeraslab.itch.io/noxkinetics) · [Privacy](https://noxkinetics.pages.dev/privacy) · [Terms](https://noxkinetics.pages.dev/terms)
