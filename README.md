<div align="center">

<img src="docs/app_icon.svg" alt="ASI logo" width="220">

# ASI

**Arch's Shapeless Icons**<br>
An Android icon pack with transparent backgrounds, recognizable logos, and more room for the artwork.

[![Latest release](https://img.shields.io/github/v/release/ArchKeyboard734/ArchsShapelessIcons?label=release&color=e31300)](../../releases/latest)
[![Android 10+](https://img.shields.io/badge/Android-10%2B-3ddc84)](#get-started)
[![Icons](https://img.shields.io/badge/icons-322-e31300)](#whats-in-it)

### [⬇ Download ASI](https://github.com/ArchKeyboard734/ArchsShapelessIcons/releases/latest/download/ASI.apk)

</div>

---

## Report a problem

[Search open issues](../../issues?q=is%3Aissue%20is%3Aopen) before [creating a new issue](../../issues/new). Include your Android version, launcher, ASI version, and details of the problem.

## What's in it

| Feature | What it does |
|---|---|
| **Shapeless icons** | Clean, transparent app logos without unnecessary borders or background shapes. |
| **Search and filter** | Browse all icons, installed apps, or apps still missing an icon. |
| **Compare** | Preview pack icons alongside the original icons on your device. |
| **Backgrounds** | Preview icons against dark grey or your wallpaper. |
| **Request icons** | Export app names, component IDs, and icon layers to help create missing icons. |

## Get started

1. [Download the latest APK](https://github.com/ArchKeyboard734/ArchsShapelessIcons/releases/latest/download/ASI.apk) and install it.
2. Open your compatible Android launcher's icon pack settings and select **ASI**.
3. Explore the ASI app to browse icons and compare them with your current icons.

## Automatic updates

Use [Obtainium](https://github.com/ImranR98/Obtainium) to follow releases.

1. Install Obtainium and select **Add App**.
2. Enter `https://github.com/ArchKeyboard734/ArchsShapelessIcons`.
3. Install ASI through Obtainium and configure automatic update checks.

Android may require confirmation for installations or updates. ASI uses a new signing key, so an older installation signed with another key must be uninstalled before installing ASI.

## Requesting icons

Open ASI, tap **Export**, and choose **Apps without an icon**. Review the exported ZIP before sharing it with an icon request. It includes app names, component IDs and the available original icon layers.

## Build it yourself

Requirements are Python 3, Java 17, Android SDK 35, and Gradle 8.7.

```sh
python3 tools/build_pack.py
gradle assembleDebug
```

Source drawings live in `icons/src/`, rendered icons in `icons/png/`, and app mappings in `icons/appfilter.json`. See [design rules](docs/DESIGN_RULES.md) and [icon workflow](docs/ICON_PROCESS.md).

GitHub Actions builds and publishes signed APKs on every push to main, using `version.txt` and the workflow run number.
