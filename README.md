《《《《《《《《不建议在网页端直接粘贴代码容易被转换或者漏掉特殊字符



ssh 服务安装
sudo apt update && sudo apt install openssh-server -y



19.07

cd && git clone -b 19.07 https://github.com/izma669/Lienol-openwrt 19.07 && cd 19.07 && ./scripts/feeds update -a && ./scripts/feeds install -a && ./scripts/feeds install -a && make menuconfig

18.06

cd && git clone -b openwrt-18.06 https://github.com/izma669/immortalwrt-openwrt 18.06 && cd 18.06 && ./scripts/feeds update -a && ./scripts/feeds install -a && ./scripts/feeds install -a && make menuconfig

21.02

cd && git clone -b openwrt-21.02 https://github.com/izma669/immortalwrt-openwrt 21.02 && cd 21.02 && ./scripts/feeds update -a && ./scripts/feeds install -a && ./scripts/feeds install -a && make menuconfig


21.02-mt798x

cd && git clone -b rework-21.02 https://github.com/izma669/immortalwrt-mt798x-rebase rework-21.02 && cd rework-21.02 && ./scripts/feeds update -a && ./scripts/feeds install -a && ./scripts/feeds install -a && make menuconfig



24.10

cd && git clone -b openwrt-24.10 https://github.com/izma669/immortalwrt-openwrt 24.10 && cd 24.10 && ./scripts/feeds update -a && ./scripts/feeds install -a && ./scripts/feeds install -a && make menuconfig



25.12

cd && git clone -b openwrt-25.12 https://github.com/izma669/immortalwrt-openwrt 25.12 && cd 25.12 && ./scripts/feeds update -a && ./scripts/feeds install -a && ./scripts/feeds install -a && make menuconfig

lede

cd && git clone -b master https://github.com/izma669/lede-openwrt lede && cd lede && ./scripts/feeds update -a && ./scripts/feeds install -a && ./scripts/feeds install -a && make menuconfig

下载DLL库，全核心编译

make download V=s -j8 && make V=s -j$(nproc)



适合测试 下载DLL库，全核心编译

./scripts/feeds update -a && ./scripts/feeds install -a && ./scripts/feeds install -a && make download V=s -j8 && make V=s -j$(nproc)


清理指定包的译缓存
彻底清除这个包的缓存（有时候 OpenWrt 的 build_dir 缓存极其顽固）：

make package/luci-app-nginx-manager/clean
# 或者更彻底一点
rm -rf build_dir/target-*/luci-app-nginx-manager




删除配置

rm -rf .config



清理临时文件,删除编译过程中的临时文件。这是最轻量的清理，可以快速尝试。

rm -rf ./tmp



清理编译产物,清除已生成的固件镜像和根文件系统，但保留已编译好的工具链和软件源码。适用于发现配置错误后重新编译，能节省一些时间。

make clean



深度清理,在make clean的基础上，还会删除所有已解压的软件源码和内核源码。这会强制系统在下次编译时重新下载和解压所有软件包，能有效清除大部分因依赖关系残留导致的体积问题。

make dirclean



完全重置,这是最彻底的清理方法。它会删除所有内容，包括已下载的源码包、编译工具链，以及你的编译配置文件（.config）。效果等同于将源码目录恢复到刚克隆时的状态

make distclean



关于推送：

GIT 新规则已经不支持密码策略了，需要生成令牌，生成方法：点击头像 Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token，并勾选 repo 权限。



提交修改并添加描述

git commit -a -m "提交你的修改描述"



推送到远端仓库

git push



清理目标插件编译目录


make package/目标插件名称/clean
