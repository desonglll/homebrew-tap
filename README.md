# desonglll Homebrew Tap

Official [Homebrew](https://brew.sh) tap for Apple-notarized native macOS apps by [@desonglll](https://github.com/desonglll).

## Installation

### ohmyclock

A hyper-focused, iPhone StandBy-inspired floating clock for macOS with Flip Clock, Quick Focus Timer, decoupled KeyCastr, and multi-layout typing analytics (QWERTY / Colemak-DH / Dvorak / Workman).

```bash
brew install --cask desonglll/tap/ohmyclock
ohmyclock
```

CLI commands included automatically:

```bash
ohmyclock                  # Launch in background
ohmyclock focus 25         # Start 25m Focus Timer
ohmyclock standby          # Toggle Fullscreen StandBy
ohmyclock privacy          # Toggle Privacy Pause
ohmyclock style flip       # Switch clock style
ohmyclock insights         # Open Typing Insights dashboard
```

To upgrade later:

```bash
brew upgrade --cask ohmyclock
```
