# yggdrasil-jumper-openwrt 25.12+

### Install trust key once

```sh
wget -qO "/etc/apk/keys/yggdrasil-jumper-feed.pem" "https://makishimuakumadev.github.io/yggdrasil-jumper-openwrt/25.12/yggdrasil-jumper-feed.pub.pem"
```

### Add repository

```sh
echo "https://makishimuakumadev.github.io/yggdrasil-jumper-openwrt/25.12/$(cat /etc/apk/arch)/packages.adb" > "/etc/apk/repositories.d/yggdrasil-jumper.list"
apk update
apk add yggdrasil-jumper
```

### Update yggdrasil-jumper

```sh
apk update
apk upgrade yggdrasil-jumper
```
