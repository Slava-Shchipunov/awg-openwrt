---
layout: default
title: "OpenWrt 25.12.7 loongarch64/generic"
---

# AmneziaWG feed

Index of [(root)](https://slava-shchipunov.github.io/awg-openwrt/) / [25.12.7](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/) / [loongarch64](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/)

- OpenWrt version: `25.12.7`
- Target: `loongarch64`
- Subtarget: `generic`
- Package architecture: `loongarch64_generic`

## Upstream OpenWrt target

[https://downloads.openwrt.org/releases/25.12.7/targets/loongarch64/generic/](https://downloads.openwrt.org/releases/25.12.7/targets/loongarch64/generic/)

## Configure Feed

```sh
mkdir -p /etc/apk/keys
wget -O /etc/apk/keys/awg-openwrt-feed.pem "https://slava-shchipunov.github.io/awg-openwrt/keys/awg-openwrt-feed.pem"
echo "https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/packages.adb" >> /etc/apk/repositories.d/customfeeds.list
```

## Install Packages

```sh
apk update
apk add amneziawg-tools kmod-amneziawg luci-proto-amneziawg
```

<script src="https://slava-shchipunov.github.io/awg-openwrt/assets/copy-code.js?v=2"></script>

## Feed files

- [Packages.manifest](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/Packages.manifest)
- [amneziawg-tools-3.1.20260812-r1.apk](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/amneziawg-tools-3.1.20260812-r1.apk)
- [feed.json](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/feed.json)
- [index.json](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/index.json)
- [kmod-amneziawg-6.12.122.3.1.20261113-r1.apk](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/kmod-amneziawg-6.12.122.3.1.20261113-r1.apk)
- [luci-i18n-amneziawg-ru-0.261221.22063.apk](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/luci-i18n-amneziawg-ru-0.261221.22063.apk)
- [luci-proto-amneziawg-3.1.0-r1.apk](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/luci-proto-amneziawg-3.1.0-r1.apk)
- [packages.adb](https://slava-shchipunov.github.io/awg-openwrt/25.12.7/loongarch64/generic/packages.adb)
