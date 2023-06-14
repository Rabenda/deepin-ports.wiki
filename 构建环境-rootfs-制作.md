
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

