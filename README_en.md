[简体中文](README.md) | [English](README_en.md)

# ImmortalWrt Build - JDCloud RE-CP-03

Building ImmortalWrt firmware for JDCloud RE-CP-03
## Device information

| Parameters | Specifications |
|------|------|
| SoC | MediaTek MT7986A (Filogic 830, 4x Cortex-A53) |
| RAM | 1GB DDR4 |
| Flash | 128GB eMMC |
| Ethernet | 4x 1GbE + 1x 2.5GbE (RTL8221B) |
| Target | mediatek/filogic |
| Profile | jdcloud_re-cp-03 |

## Directory structure

```
openwrt-AX6000/
├── .github/workflows/
│   └── build-openwrt.yml          # GitHub Actions 工作流
├── scripts/
│   └── build-local.sh             # 本地构建脚本
├── configs/
│   └── jdcloud-recp03.seed        # 设备 seed 配置（核心！）
├── custom-packages/               # 自定义包目录
│   └── README.md
├── files/                         # 自定义文件（直接拷贝到固件）
│   └── etc/uci-defaults/
│       └── 99-custom-init         # 首次启动初始化脚本
├── feeds.conf.default             # 自定义 feeds 源
├── diy-part1.sh                   # 预处理脚本（feeds 之后，defconfig 之前）
└── diy-part2.sh                   # 后处理脚本（defconfig 之后，make 之前）
```

## Quick Start

### Method 1: GitHub Actions build

1. Fork this repository to your GitHub account
2. Enter the Actions page and select "Build ImmortalWrt for JDCloud RE-CP-03"
3. Click "Run workflow" and select parameters:
   - `openwrt_tag`: version branch, default `openwrt-24.10`
   - `upload_firmware`: Whether to upload to Release
   - `ssh`: Enable SSH debugging (optional)
4. Wait for the build to complete (about 2-3 hours)
5. Download the firmware in Artifacts or Releases

### Method 2: Local build

**Requirements**: Ubuntu 20.04+ (native or WSL2), with 16GB+ RAM and 50GB+ disk space recommended

```bash
# 克隆本仓库
git clone https://github.com/YOUR_USERNAME/openwrt-AX6000.git
cd openwrt-AX6000

# 安装依赖 + 开始构建
bash scripts/build-local.sh

# 带菜单配置
bash scripts/build-local.sh --menuconfig

# 清理后重新构建
bash scripts/build-local.sh --clean

# 指定版本
bash scripts/build-local.sh --tag v24.10.0
```

After the build is complete the firmware is located at:
```
openwrt/bin/targets/mediatek/filogic/
```

## Custom configuration

### Modify software package

Edit `configs/jdcloud-recp03.seed` in the format `CONFIG_PACKAGE_xxx=y` or `CONFIG_PACKAGE_xxx=n`.

Quickly view all available packages:
```bash
cd openwrt && make menuconfig
```

### Add custom package

1. Put your package (including Makefile) into the `custom-packages/` directory
2. Or add the `git clone` command in `diy-part1.sh`

### Modify default configuration

Edit `files/etc/uci-defaults/99-custom-init`, the script is automatically executed on first boot.

### Add third-party feeds

Edit `feeds.conf.default` and uncomment the sources you need.

## Flashing method

1. Download the official migration firmware: `openwrt-mediatek-mt7986-jdcloud_re-cp-03-vendor-migration.bin`
2. Flash the migrated firmware through the original firmware web page or third-party UBOOT
3. Then flash the compiled firmware through the sysupgrade page of ImmortalWrt

Default IP: `192.168.1.1` (if modified, see UCI defaults)

## Troubleshooting

**Q: How long does it take to build?**
A: First build takes about 2-4 hours (depending on CPU performance), incremental builds take about 15-30 minutes.

**Q: What should I do if the Actions build times out?**
A: GitHub Actions is limited to 6 hours, and a normal ImmortalWrt build takes about 2-3 hours, which is enough.

**Q: How to reduce the size of firmware?**
A: Use `=n` in the seed file to disable unnecessary packages or remove Docker related configurations.

**Q: Wireless not working?**
A: Confirm that `kmod-mt7986-firmware` and `wpad-openssl` are enabled. The RE-CP-03’s wireless is built into the SoC.

## License

MIT
