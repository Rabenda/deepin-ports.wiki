# 环境搭建

根据本文的指引，可以获得一个 `deepin riscv64/loong64` 的构建环境

## 基本系统环境
Ubuntu 21.10/Debian 12 要求支持 带zstd压缩的dpkg

## Debian 升级到 bookworm

```conf
# /etc/apt/sources. List
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm main contrib non-free non-free-firmware
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm main contrib non-free non-free-firmware

deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-updates main contrib non-free non-free-firmware
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-updates main contrib non-free non-free-firmware

deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-backports main contrib non-free non-free-firmware
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-backports main contrib non-free non-free-firmware

# deb https://mirrors.tuna.tsinghua.edu.cn/debian-security bookworm-security main contrib non-free non-free-firmware
# # deb-src https://mirrors.tuna.tsinghua.edu.cn/debian-security bookworm-security main contrib non-free non-free-firmware

deb https://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
# deb-src https://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
```

## 安装基本软件

```bash
sudo apt update
sudo apt install -y \
	sbuild build ca-certificates apt-transport-https devscripts mmdebstrap debootstrap

# 非native环境请安装
sudo apt install -y qemu-system-misc qemu-user-static binfmt-support
```

