
#

## 安装 mmdebstrap

```
sudo apt update
sudo apt install -y mmdebstrap debootstrap
```

## 修正环境

```bash
# 创建 beige 软连接
sudo ln -s /usr/share/debootstrap/scripts/sid /usr/share/debootstrap/scripts/beige

# loongarch64 archname 修正
sudo sed -i 's/loongarch64/loong64/' /usr/share/debootstrap/functions
# loongarch64 mmdebstrap workaround
sudo cp -v /usr/lib/arch-test/riscv64 /usr/lib/arch-test/loong64
sudo sed -i "/riscv64  => 'riscv64',/aloong64  => 'loongarch64'," /usr/bin/mmdebstrap
```

## 制作 rootfs

ARCH=riscv64 出 riscv64 版本
ARCH=loong64 出 loongarch64 版本

SUFFIX 可选 {-port-stage1,-stage2,-stage1}
loong64 只有 -port-stage1

```bash
export ARCH=riscv64
export SUFFIX=-port-stage1
sudo mmdebstrap --arch=${ARCH} --variant=build \
	--aptopt='Acquire::ForceHash "sha256";' \
	--include=fakeroot,build-essential,ca-certificates,apt-transport-https \
	beige beige-${ARCH}${SUFFIX}-sbuild.tar.xz \
	"deb [trusted=yes] https://mirror.iscas.ac.cn/deepin-riscv/deepin-${SUFFIX}/ beige main"
```

