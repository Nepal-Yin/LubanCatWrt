# **Lubancat 2N OpenWrt 25.12 编译**

## 安装编译依赖
```
apt install -y ack antlr3 asciidoc autoconf automake autopoint binutils bison build-essential bzip2 ccache clang cmake cpio curl device-tree-compiler flex gawk gcc-multilib g++-multilib gettext genisoimage git gperf haveged help2man intltool libc6-dev-i386 libelf-dev libfuse-dev libglib2.0-dev libgmp3-dev libltdl-dev libmpc-dev libmpfr-dev libncurses5-dev libncursesw5-dev libpython3-dev libreadline-dev libssl-dev libtool llvm lrzsz libnsl-dev ninja-build p7zip p7zip-full patch pkgconf python3 python3-pyelftools python3-setuptools qemu-utils rsync scons squashfs-tools subversion swig texinfo uglifyjs upx-ucl unzip vim wget xmlto xxd xz-utils zlib1g-dev screen zstd

apt autoremove -y
```

## 下载源代码，更新 feeds 并选择配置
```
cd /opt/

git clone -b v25.12 https://github.com/Nepal-Yin/LubanCatWrt.git

screen -S A1

cd LubanCatWrt/

./scripts/feeds update -a
./scripts/feeds install -a

rm -rf feeds/packages/net/{xray-core,v2ray-geodata,sing-box,chinadns-ng,dns2socks,hysteria,ipt2socks,microsocks,naiveproxy,shadowsocks-rust,shadowsocksr-libev,simple-obfs,tcping,v2ray-plugin,xray-plugin,geoview,shadow-tls,smartdns}
git clone https://github.com/Openwrt-Passwall/openwrt-passwall-packages package/passwall-packages
rm -rf feeds/luci/applications/luci-app-passwall
git clone https://github.com/Openwrt-Passwall/openwrt-passwall2 package/passwall2-luci

mkdir -p package/luci-app-diskman && \
wget https://raw.githubusercontent.com/lisaac/luci-app-diskman/master/applications/luci-app-diskman/Makefile -O package/luci-app-diskman/Makefile
mkdir -p package/parted && \
wget https://raw.githubusercontent.com/lisaac/luci-app-diskman/master/Parted.Makefile -O package/parted/Makefile

git clone https://github.com/gSpotx2f/luci-app-temp-status.git package/temp-status-packages
git clone https://github.com/gSpotx2f/luci-app-cpu-status.git package/cpu-status-packages

git clone https://github.com/jerrykuku/luci-theme-argon.git package/luci-theme-argon

make defconfig
cat config/lubancat2n_defconfig > .config

make menuconfig
```

## 下载 dl 库，编译固件 （-j 后面是线程数，第一次编译推荐用单线程）
```
make download -j8
wget https://twds.dl.sourceforge.net/project/immortalwrt/sources/simple-obfs-0.0.5.tar.zst -O dl/simple-obfs-0.0.5.tar.zst

make V=s -j1
```

## 如果使用的root用户进行编译：
```
make V=s -j1 FORCE_UNSAFE_CONFIGURE=1 RUST_BACKTRACE=1
```

## 二次编译：
```
cd LubanCatWrt
git pull
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
make download -j8
make V=s -j$(nproc)
```

## 如果需要重新配置：
```
rm -rf .config
make menuconfig
make V=s -j$(nproc)
```

## 编译完成后输出路径：bin/targets
