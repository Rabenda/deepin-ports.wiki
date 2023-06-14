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

## 设置 `sbuild`

```bash
# 免 sudo 执行 sbuild
sudo sbuild-adduser $USER
```

添加以下内容到 `~/.sbuildrc`
```conf
#$chroot_mode = 'unshare';
#$distribution = 'unstable';
#$distribution = 'beige';

# openjdk-17 
$stalled_pkg_timeout = 600;

# disable autopkgtest
$run_autopkgtest = 0;
$autopkgtest_root_args = '';
$autopkgtest_opts = [ '--apt-upgrade', '--', 'unshare', '--release', '%r', '--arch', '%a' ];

# disable lintian
$run_lintian = 0;
$lintian = 'lintian';
$lintian_require_success = 0;

$build_arch = 'riscv64';
$build_arch_all = 1;
$build_arch_any = 1;
$build_source = 1;
$clean_source = 1;

#$build_arch = 'loong64';
#$build_arch_all = 0;
#$build_arch_any = 1;
#$build_source = 0;
#$clean_source = 1;

#$ENV{'DEB_BUILD_OPTIONS'} = 'parallel=32';
#$ld_library_path = '/usr/lib/gcc-snapshot/lib';
#$path = '/usr/lib/gcc-snapshot/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games';

#$dpkg_buildpackage_user_options = [ '-d', '-us', '-uc', '-sa' ];
$dpkg_buildpackage_user_options = [ '-d', '-us', '-uc', '-sa', '-Jauto' ];
#$build_dep_resolver = 'aptitude';

#$resolve_alternatives = 'aptitude';

$external_commands = {
"chroot-update-failed-commands" => [ [ '%SBUILD_SHELL' ] ],
"build-deps-failed-commands" => [ [ '%SBUILD_SHELL' ] ],
"build-failed-commands" => [ [ '%SBUILD_SHELL' ] ],
"chroot-setup-commands" => [ [ 'echo "Acquire::ForceHash \"sha256\";" > /etc/apt/apt.conf.d/99-build.conf' ] ],
};

$apt_update = 1;
$apt_update_archive_only = 1;
$apt_upgrade = 1;

#$dpkg_source = 'dpkg-source';
#$dpkg_source_opts = [ '-b' ];
```

## 基本环境设置

```bash
# 创建 beige 软连接
sudo ln -s /usr/share/debootstrap/scripts/sid /usr/share/debootstrap/scripts/beige

# loongarch64 archname 修正
sudo sed -i 's/loongarch64/loong64/' /usr/share/debootstrap/functions
# loongarch64 mmdebstrap workaround
sudo cp -v /usr/lib/arch-test/riscv64 /usr/lib/arch-test/loong64
sudo sed -i "/riscv64  => 'riscv64',/aloong64  => 'loongarch64'," /usr/bin/mmdebstrap
```

# 创建构建环境

部分环境假设 schroot 视情况修改
测试构建的软件包是 bc - https://opentuna.cn/debian/pool/main/b/bc/bc_1.07.1-3.dsc

## deepin-port-stage1

### riscv64

```bash
# 假设 schroot 环境叫 beige-riscv64-port-stage1-sbuild
sudo sbuild-createchroot \
	--arch=riscv64 \
	--chroot-mode=schroot \
	--chroot-suffix=-port-stage1-sbuild \
	--merged-usr \
	--keyring='' \
	--no-deb-src \
	--include=ca-certificates,apt-transport-https,eatmydata \
	--extra-repository="deb [trusted=yes] https://mirror.iscas.ac.cn/deepin-riscv/deepin-stage2/ beige main" \
	--extra-repository="deb [trusted=yes] https://mirror.iscas.ac.cn/deepin-riscv/deepin-stage1/ beige main" \
	beige /srv/chroot/beige-riscv64-port-stage1-sbuild \
	https://mirror.iscas.ac.cn/deepin-riscv/deepin-port-stage1/

# 清理部分环境不正确的位置
sudo sed -i 's/deb http/deb [trusted=yes] http/g' /srv/chroot/beige-riscv64-port-stage1-sbuild/etc/apt/sources.list
sudo rm -rf /srv/chroot/beige-riscv64-port-stage1-sbuild/var/lib/apt/lists/*
echo "command-prefix=eatmydata" | sudo tee -a /etc/schroot/chroot.d/beige-riscv64-port-stage1-sbuild-*

# 测试环境正确性
sbuild -d beige --arch=riscv64 -c beige-riscv64-port-stage1-sbuild https://opentuna.cn/debian/pool/main/b/bc/bc_1.07.1-3.dsc
```

### loong64

```bash
sudo sbuild-createchroot \
	--arch=loong64 \
	--chroot-mode=schroot \
	--chroot-suffix=-port-stage1-sbuild \
	--merged-usr \
	--keyring='' \
	--no-deb-src \
	--include=ca-certificates, apt-transport-https,eatmydata \
	beige /srv/chroot/beige-loong64-port-stage1-sbuild \
	https://mirror.iscas.ac.cn/deepin-riscv/deepin-port-stage1/

# 清理部分环境不正确的位置
sudo sed -i 's/deb http/deb [trusted=yes] http/g' /srv/chroot/beige-loong64-port-stage1-sbuild/etc/apt/sources.list
sudo rm -rf /srv/chroot/beige-loong64-port-stage1-sbuild/var/lib/apt/lists/*
echo "command-prefix=eatmydata" | sudo tee -a /etc/schroot/chroot.d/beige-loong64-port-stage1-sbuild-*

# 测试环境正确性
sbuild -d beige --arch=loong64 -c beige-loong64-port-stage1-sbuild https://opentuna.cn/debian/pool/main/b/bc/bc_1.07.1-3.dsc
```

## deepin-stage2

deepin-stage2 只有 riscv64
相关obs: https://build.tarsier-infra.com/project/show/home:revy:deepin-riscv-stage2

### riscv64

```bash
sudo sbuild-createchroot \
	--arch=riscv64 \
	--chroot-mode=schroot \
	--chroot-suffix=-stage2-sbuild \
	--merged-usr \
	--keyring='' \
	--no-deb-src \
	--include=ca-certificates,apt-transport-https,eatmydata \
	--extra-repository="deb [trusted=yes] https://mirror.iscas.ac.cn/deepin-riscv/deepin-stage1/ beige main" \
	beige /srv/chroot/beige-riscv64-stage2-sbuild \
	https://mirror.iscas.ac.cn/deepin-riscv/deepin-stage2/

# 清理部分环境不正确的位置
sudo sed -i 's/deb http/deb [trusted=yes] http/g' /srv/chroot/beige-riscv64-stage2-sbuild/etc/apt/sources.list
sudo rm -rf /srv/chroot/beige-riscv64-stage2-sbuild/var/lib/apt/lists/*
echo "command-prefix=eatmydata" | sudo tee -a /etc/schroot/chroot.d/beige-riscv64-stage2-sbuild-*

# 测试环境正确性
sbuild -d beige --arch=riscv64 -c beige-riscv64-stage2-sbuild https://opentuna.cn/debian/pool/main/b/bc/bc_1.07.1-3.dsc
```

## deepin-stage1

deepin-stage1 只有 riscv64 现在只有辅助构建功能 已经不在更新

### riscv64

```bash
sudo sbuild-createchroot \
	--arch=riscv64 \
	--chroot-mode=schroot \
	--chroot-suffix=-stage1-sbuild \
	--merged-usr \
	--keyring='' \
	--no-deb-src \
	--include=ca-certificates,apt-transport-https,eatmydata \
	beige /srv/chroot/beige-riscv64-stage1-sbuild \
	https://mirror.iscas.ac.cn/deepin-riscv/deepin-stage1/

# 清理部分环境不正确的位置
sudo sed -i 's/deb http/deb [trusted=yes] http/g' /srv/chroot/beige-riscv64-stage1-sbuild/etc/apt/sources.list
sudo rm -rf /srv/chroot/beige-riscv64-stage1-sbuild/var/lib/apt/lists/*
echo "command-prefix=eatmydata" | sudo tee -a /etc/schroot/chroot.d/beige-riscv64-stage1-sbuild-*

# 测试环境正确性
sbuild -d beige --arch=riscv64 -c beige-riscv64-stage1-sbuild https://opentuna.cn/debian/pool/main/b/bc/bc_1.07.1-3.dsc
```

# 打包命令相关

```bash
# 基本命令
sbuild -d beige --arch=riscv64 -c <package-env> <package.dsc>

# package-env 可选项
beige-riscv64-stage1-sbuild # deepin-stage1
beige-riscv64-stage2-sbuild # deepin-stage2
beige-riscv64-port-stage1-sbuild # deepin-port-stage1 这个一般用不到 是一个loong/riscv并源的实验项目

# package.dsc
bc_1.07.1-3.dsc # 当前目录有的软件dsc
https://deb.debian.org/debian/pool/main/b/bc/bc_1.07.1-3.dsc # 互联网上有的 会进行优先下载 然后在打包

# 例子 打包bc
sbuild -d beige --arch=riscv64 -c beige-riscv64-stage1-sbuild https://opentuna.cn/debian/pool/main/b/bc/bc_1.07.1-3.dsc
```

打包完成目录会存留以下内容

```
-rw-r--r--  1 deepin deepin  93276 May  1 19:36 bc-dbgsym_1.07.1-3_riscv64.deb
-rw-r--r--  1 deepin deepin  23384 May  1 19:36 bc_1.07.1-3.debian.tar.xz
-rw-r--r--  1 deepin deepin    999 May  1 19:36 bc_1.07.1-3.dsc
-rw-r--r--  1 deepin deepin   3471 May  1 19:34 bc_1.07.1-3_riscv64-2023-05-01T11:33:57Z.build
-rw-r--r--  1 deepin deepin  74050 May  1 19:36 bc_1.07.1-3_riscv64-2023-05-01T11:34:25Z.build
lrwxrwxrwx  1 deepin deepin     46 May  1 19:34 bc_1.07.1-3_riscv64.build -> bc_1.07.1-3_riscv64-2023-05-01T11:34:25Z.build
-rw-r--r--  1 deepin deepin   6058 May  1 19:36 bc_1.07.1-3_riscv64.buildinfo
-rw-r--r--  1 deepin deepin   2997 May  1 19:36 bc_1.07.1-3_riscv64.changes
-rw-r--r--  1 deepin deepin 106160 May  1 19:36 bc_1.07.1-3_riscv64.deb
-rw-r--r--  1 deepin deepin 419850 May  1 19:36 bc_1.07.1.orig.tar.gz
-rw-r--r--  1 deepin deepin  65236 May  1 19:36 dc-dbgsym_1.07.1-3_riscv64.deb
-rw-r--r--  1 deepin deepin  69912 May  1 19:36 dc_1.07.1-3_riscv64.deb

```
打包日志都会保存一个带时间戳的日志 默认build会指向最新打包日志