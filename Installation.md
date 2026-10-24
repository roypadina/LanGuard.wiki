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

## Build from source

```bash
git clone https://github.com/roypadina/LanGuard.git
cd LanGuard
xcodebuild -workspace LanGuard.xcworkspace -scheme LanGuard -configuration Release build
cp -R ~/Library/Developer/Xcode/DerivedData/LanGuard-*/Build/Products/Release/LanGuard.app /Applications/
open /Applications/LanGuard.app
```

The app lives in the menu bar — no Dock icon.

On first launch:
- Click **Allow** on the notification prompt if you want toggle banners.
- LanGuard registers itself as a **login item** (re-registers automatically if you later move
  the app; prompts you if macOS needs approval).

## Uninstall

```bash
brew uninstall --cask languard      # if installed via Homebrew
# or drag /Applications/LanGuard.app to the Trash

defaults delete com.roy.languard     # forget all settings (optional)
```

Also remove it under **System Settings → General → Login Items** if still listed.
