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
