# Installation

## Terminal client

```bash
npm i -g prism-tui            # Node users
pipx install prism-tui        # Python users
brew install --cask moderniselife/prism/prism-tui
winget install ModerniseLife.PrismTUI
```

Or grab a static binary from
[GitHub releases](https://github.com/moderniselife/prism/releases) — no
runtime needed anywhere. From source: `go run ./tui` (Go 1.23+).

## macOS app

```bash
./build.sh
open "build/Prism.app"   # optionally move it to /Applications
```

Requires macOS 14+ and the Xcode Command Line Tools. The app is ad-hoc
signed; on first launch right-click it once and choose Open to satisfy
Gatekeeper. The Homebrew cask (`brew install --cask moderniselife/prism/prism`)
clears quarantine automatically.

## Windows app

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
to build (`dotnet build windows/CursorProfiles.csproj -c Release`).
End users should take the published single-file `Prism.exe` from GitHub
releases (or Winget): runtime and dependencies bundled, no .NET install needed.

## Linux app

Requires GTK 4.10+, libadwaita 1.2+ and PyGObject:

```bash
# Debian/Ubuntu
sudo apt install python3-gi gir1.2-gtk-4.0 gir1.2-adw-1 python3-cairo
python3 linux/prism.py
```
