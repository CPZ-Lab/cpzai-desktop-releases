<div align="center">

<a href="https://ai.cpz-lab.com/download">
  <img src="https://mcp.cpz-lab.com/icon-512.png" alt="CPZAI" width="76">
</a>

# CPZAI Desktop

**The operating system for systematic trading, at your workstation.**

[![Latest Release](https://img.shields.io/github/v/release/CPZ-Lab/cpzai-desktop-releases?style=flat-square&color=0c99fa&labelColor=0a0a0a&label=release)](https://github.com/CPZ-Lab/cpzai-desktop-releases/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-13%2B%20Universal-0a0a0a?style=flat-square&labelColor=0a0a0a)](https://github.com/CPZ-Lab/cpzai-desktop-releases/releases/latest/download/CPZAI.dmg)
[![Windows](https://img.shields.io/badge/Windows-10%2B%20x64-0a0a0a?style=flat-square&labelColor=0a0a0a)](https://github.com/CPZ-Lab/cpzai-desktop-releases/releases/latest/download/CPZAI-Setup.exe)

<a href="https://ai.cpz-lab.com/download">Download Page</a> &middot;
<a href="https://github.com/CPZ-Lab/cpzai-desktop-releases/releases">All Releases</a> &middot;
<a href="https://ai.cpz-lab.com">CPZAI</a> &middot;
<a href="https://github.com/CPZ-Lab/homebrew-tap">CLI</a>

</div>

---

Official desktop binary distribution for [CPZAI](https://ai.cpz-lab.com). Run a dedicated command center for your strategies, real-time market data, P/L, risk alerts, and Simons, your AI quant partner.

> **Release distribution only.** This repository is public solely to serve signed desktop installers for [ai.cpz-lab.com/download](https://ai.cpz-lab.com/download). No application source code is hosted here; the desktop source is maintained privately by CPZ Capital Ltd.

## Download

| Operating System | Installer | Requirements | Signing |
| :--- | :--- | :--- | :--- |
| **macOS** | [**CPZAI.dmg**](https://github.com/CPZ-Lab/cpzai-desktop-releases/releases/latest/download/CPZAI.dmg) | macOS 13 or later (Apple silicon & Intel universal) | Signed and notarized by `CPZ CAPITAL LTD` |
| **Windows** | [**CPZAI-Setup.exe**](https://github.com/CPZ-Lab/cpzai-desktop-releases/releases/latest/download/CPZAI-Setup.exe) | Windows 10 or later (64-bit) | Official release installer |

You can also download from [ai.cpz-lab.com/download](https://ai.cpz-lab.com/download) or browse versioned releases and SHA-256 asset digests under [Releases](https://github.com/CPZ-Lab/cpzai-desktop-releases/releases).

## Verify your macOS download

Every macOS release is signed with the `CPZ CAPITAL LTD` Developer ID certificate and notarized by Apple with a stapled ticket:

```bash
spctl --assess --type open --context context:primary-signature --verbose=4 CPZAI.dmg
xcrun stapler validate CPZAI.dmg
```

Compare file checksums against the SHA-256 digest published on the corresponding [GitHub Release](https://github.com/CPZ-Lab/cpzai-desktop-releases/releases/latest):

```bash
shasum -a 256 CPZAI.dmg
```

## CPZAI on every screen

| Surface | Where to get it |
| :--- | :--- |
| **Web** | [ai.cpz-lab.com](https://ai.cpz-lab.com) |
| **macOS & Windows** | [ai.cpz-lab.com/download](https://ai.cpz-lab.com/download) (direct downloads above) |
| **iPhone & iPad** | [App Store](https://apps.apple.com/us/app/cpzai/id6759304383) |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.cpzlab.aquila) |
| **Terminal (CLI)** | `brew install --cask cpz-lab/tap/cpzai` ([CPZ-Lab/homebrew-tap](https://github.com/CPZ-Lab/homebrew-tap)) |

Note that CPZAI for Mac is a native desktop application, distinct from the iPhone and iPad app on the App Store.

---

<p align="center">
  <sub>CPZAI is institutional systematic trading infrastructure software from CPZ Capital Ltd. It does not provide financial or investment advice. All trading decisions carry risk of loss.</sub>
</p>
