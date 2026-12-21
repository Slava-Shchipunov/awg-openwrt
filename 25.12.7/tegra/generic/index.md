---
layout: default
title: "OpenWrt 25.12.7 tegra/generic"
---

# AmneziaWG feed

Index of [(root)](https://slava-shchipunov.github.io/awg-openwrt/) / [25.12.7](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/) / [tegra](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/)

- OpenWrt version: `25.12.7`
- Target: `tegra`
- Subtarget: `generic`
- Package architecture: `arm_cortex-a9_vfpv3-d16`

## Upstream OpenWrt target

[https://downloads.openwrt.org/releases/25.12.7/targets/tegra/generic/](https://downloads.openwrt.org/releases/25.12.7/targets/tegra/generic/)

## Configure Feed

```sh
mkdir -p /etc/apk/keys
wget -O /etc/apk/keys/awg-openwrt-feed.pem "https://slava-shchipunov.github.io/awg-openwrt/keys/awg-openwrt-feed.pem"
echo "https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/packages.adb" >> /etc/apk/repositories.d/customfeeds.list
```

## Install Packages

```sh
apk update
apk add amneziawg-tools kmod-amneziawg luci-proto-amneziawg
```

<script src="https://slava-shchipunov.github.io/awg-openwrt/assets/copy-code.js?v=2"></script>

## Feed files

- [Packages.manifest](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/Packages.manifest)
- [amneziawg-tools-3.1.20260812-r1.apk](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/amneziawg-tools-3.1.20260812-r1.apk)
- [feed.json](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/feed.json)
- [index.json](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/index.json)
- [kmod-amneziawg-6.12.122.3.1.20261113-r1.apk](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/kmod-amneziawg-6.12.122.3.1.20261113-r1.apk)
- [luci-i18n-amneziawg-ru-0.261221.22826.apk](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/luci-i18n-amneziawg-ru-0.261221.22826.apk)
- [luci-proto-amneziawg-3.1.0-r1.apk](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/luci-proto-amneziawg-3.1.0-r1.apk)
- [packages.adb](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/tegra/generic/packages.adb)
