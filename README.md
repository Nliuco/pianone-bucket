# pianone-bucket

[English](README.md) | [简体中文](README.zh-CN.md)

A curated Scoop bucket for useful apps not yet available in established official or community buckets, such as `main` and `extras`.

This bucket aims to stay small and maintainable. Apps are considered based on their usefulness, trustworthy sources, reliable downloads and checksums, Scoop-compatible install and uninstall behavior, and ongoing maintenance cost.

## Available apps

| App (manifest name) | Description |
| --- | --- |
| [Foundation Sunshine](https://github.com/AlkaidLab/foundation-sunshine) (`foundation-sunshine`) | Low-latency game and desktop streaming to Moonlight clients, with virtual display support. |
| [Hex Helper](https://github.com/steampunkboy666/hex-helper) (`hex-helper`) | Build and augment advice for League of Legends ARAM Mayhem. |
| [Moonlight V+ for PC](https://github.com/qiin2333/moonlight-qt) (`moonlight-vplus`) | Enhanced Moonlight desktop client with Foundation Sunshine extensions. |
| [NatPierce](https://www.natpierce.cn/) (`natpierce`) | Network tunneling and virtual networking. |
| [PP Piano Keyboard](https://github.com/Peiratooo/Peirato-s-Piano-Keyboard) (`pp-piano-keyboard`) | Piano playing with computer or MIDI keyboards, visualization, and MIDI playback and practice. |
| [ToDesk](https://www.todesk.com/) (`todesk`) | Remote control and support for computers, with file transfer. |
| [Wu10Man](https://github.com/WereDev/Wu10Man) (`wu10man`) | Manage Windows updates, services, and preinstalled apps (upstream discontinued). |
| [Zed ZH_CN](https://github.com/ReachForStar/zed-ZH_CN) (`zed-zh-cn`) | Zed code editor with Simplified Chinese localization. |

## Usage

Add the bucket:

```pwsh
scoop bucket add pianone-bucket https://github.com/Nliuco/pianone-bucket
```

Install an app from it:

```pwsh
scoop install pianone-bucket/<app-name>
```

Replace `<app-name>` with the manifest name.

## App inclusion and removal requests

pianone-bucket is an independently maintained, noncommercial personal Scoop bucket. This repository maintains installation manifests for third-party software. Scoop uses the links in those manifests to download software from upstream release channels. Where possible, the manifests list the project homepage and license. Each software project's license governs its use and distribution.

If you are a software author or rights holder and would like a manifest removed from this bucket, please contact me through [GitHub Issues](https://github.com/Nliuco/pianone-bucket/issues) and include the software name. I will remove the manifest as soon as possible after verifying the request.

## Contributing

Before proposing an app, check whether it is already available in established official or community Scoop buckets, such as `main` and `extras`. Please include its official project and download sources, and explain why it is useful to maintain here.

New manifests should follow the [Scoop app manifest guidelines](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) and the [Scoop contribution guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md).
