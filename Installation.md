# Installation

## Requirements

macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary)

## Homebrew (recommended)

```bash
brew install --cask roypadina/tap/languard
```

LanGuard releases are **self-signed with a stable identity, so permissions survive updates (not notarized, so first launch still needs Open Anyway)**. On first launch macOS blocks it. Either
open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** (right-click → Open no longer works on macOS 15+), or clear quarantine once:

```bash
xattr -dr com.apple.quarantine "/Applications/LanGuard.app"
```

## Updating

- In the app (1.3.0 and later): LanGuard checks once a day and asks before installing a new version; tick **Automatically download and install updates** in that prompt to skip the question. Check by hand with **Check for Updates…** in the About window or Settings → About. An update installed this way needs no `xattr` step.
- Homebrew: `brew upgrade --cask languard`

## Build from source

```bash
git clone https://github.com/roypadina/LanGuard.git
cd LanGuard
xcodebuild -workspace LanGuard.xcworkspace -scheme LanGuard -configuration Release build
cp -R ~/Library/Developer/Xcode/DerivedData/LanGuard-*/Build/Products/Release/LanGuard.app /Applications/
open /Applications/LanGuard.app
```

The app lives in the menu bar — no Dock icon, except while Settings, About or Welcome is open.

On first launch:
- A **Welcome** window explains what LanGuard does and where the icon is (re-open it from Settings › About › **Welcome Guide…**).
- Click **Allow** on the notification prompt if you want toggle banners.
- Turn on **Open at Login** in the Welcome window or Settings › General if you want it to start with your Mac (it is off until you do).

## Uninstall

```bash
brew uninstall --cask languard      # if installed via Homebrew
# or drag /Applications/LanGuard.app to the Trash

defaults delete com.roy.languard     # forget all settings (optional)
```

Also remove it under **System Settings → General → Login Items** if still listed.
