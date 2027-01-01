# KitchenSmith releases

> [!TIP]
> **Support KitchenSmith.** KitchenSmith is free. If it helps you, please consider a donation to support its development: [**Donate $20 on GitHub Sponsors**](https://github.com/sponsors/VibeForgeDev/sponsorships?sponsor=VibeForgeDev&frequency=one-time&amount=20) (one time; you can change the amount, or choose monthly).

This repo holds the downloads for **KitchenSmith**: a household recipe library, meal calendar, pantry and pantry-aware shopping list, on a Windows PC and on phones. The source code is private; this repo has only the release files.

## Download

Open the [Releases page](https://github.com/VibeForgeDev/meal-planner-releases/releases) and download from the newest release:

- **Windows:** `KitchenSmith-<version>.msi`. Run it; it installs for your Windows account only.
- **Android:** `KitchenSmith-<version>.apk`. Open it on the phone and allow your browser or file app to install it.
- **iPhone:** not downloaded from here; it is installed through TestFlight.
- **Chrome extension** (optional): `KitchenSmith-extension-<version>.zip`. It sends a recipe from a website to KitchenSmith on the same Windows PC; see [Chrome extension](#chrome-extension).

Installed copies of the apps check this repo when they open (at most once a day) and offer new versions in **Settings > Updates**, so you only download by hand once.

## Chrome extension

Install KitchenSmith on the Windows PC first. Then:

1. Download `KitchenSmith-extension-<version>.zip` from the newest release, right-click it and choose **Extract All**. Keep the folder somewhere permanent, because Chrome runs the extension from it.
2. In Chrome, open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the `KitchenSmith-extension` folder that has `manifest.json` in it.
4. With KitchenSmith running, open a recipe page and click the extension's icon. The recipe opens in KitchenSmith for you to review before it is saved.

The extension does not update itself. For a new version, download the new zip, replace the folder's contents, and click the reload arrow on the extension's card in `chrome://extensions`.

## What's in each release

- `KitchenSmith-<version>.msi` and `KitchenSmith-<version>.apk`: the apps.
- `KitchenSmith-extension-<version>.zip`: the Chrome extension, which has its own version number.
- `latest.json`: the versions, sizes and SHA-256 checksums the apps check before installing an update.
- `latest.json.sig`: a signature over that file. The apps install an update only when it is signed with KitchenSmith's release key, and Android installs one only when it is signed by the same key as the app already on the phone.

## License

Copyright (c) 2026 VibeForgeDev. All rights reserved. See [LICENSE](LICENSE).
