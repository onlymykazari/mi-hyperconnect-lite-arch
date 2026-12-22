# mi-hyperconnect-lite (Arch Linux PKGBUILD)

[Mi HyperConnect Lite](https://github.com/Aurum807/mi-hyperconnect-lite) 的 Arch Linux 打包仓库，
同时支持 **Arch Linux ARM / Omarchy aarch64** 与 **x86_64**。

上游 Release 目前只提供 Linux x86_64 预编译包，因此本仓库从固定版本的源码归档构建：

- 使用系统 Rust（`edition = "2024"`，要求 Rust ≥ 1.92）与上游 `Cargo.lock` 进行锁定构建；
- 通过 `cargo build --release --locked` 编译纯 Rust 协议栈与 `egui` 桌面端；
- 安装 `mi-hyperconnect` 到 `/usr/bin`，并安装桌面入口、SVG 图标、MIT 许可与第三方声明文件；
- 应用 `fix-linux-gtk-tray.patch`：修复上游 Linux 端未初始化 GTK 就创建 AppIndicator 托盘导致的启动崩溃
  （`GTK has not been initialized. Call gtk::init first.`），并在托盘循环中泵送 GTK 事件；
- 应用 `fix-linux-ui-compat.patch`：
  - 补齐 `noto-fonts-cjk-vf` 的字体路径 `/usr/share/fonts/noto-cjk/NotoSansCJK-VF.otf.ttc` 并自动扫描常见 CJK 字体目录，解决界面中文显示为方块的问题；
  - 修复 Wayland HiDPI（scale=2）下 eframe 0.31 把窗口尺寸错误放大一倍（`448x536` 变成 `896x1072`）的问题；
  - 修复重复启动/托盘打开设置时单实例 IPC 反复派生 `--settings` 进程导致的假死与进程风暴。

## 本地使用 yay 安装/重建

```sh
git clone https://github.com/onlymykazari/mi-hyperconnect-lite-arch.git
cd mi-hyperconnect-lite-arch
yay -Bi .
```

只构建不安装：

```sh
makepkg -f
```

生成的包位于当前目录（或由 CI 生成到 `dist/`）。安装后命令为 `mi-hyperconnect`，
应用菜单中显示为 **Mi HyperConnect Lite / 小米互联轻量版**。

## 常用命令

```sh
mi-hyperconnect              # 打开三步向导 / 设置中心
mi-hyperconnect --daemon     # 纯后台守护模式（托盘 + 局域网发现/互传）
mi-hyperconnect --settings   # 直接打开设置中心
mi-hyperconnect --send-ui [文件或文件夹...]
mi-hyperconnect --status     # 查看配置、账号与局域网设备
mi-hyperconnect --send 文件...  # 无界面 CLI 直发
```

配置与数据默认保存在 XDG 目录：

- 配置：`~/.config/mi-hyperconnect-lite/config.json`
- 数据/账号/日志：`~/.local/share/mi-hyperconnect-lite/`

## 自动跟版

`.github/workflows/update.yml` 每天定时（也可在 Actions 页面手动触发）执行
`scripts/update-upstream.py`：

1. 查询 `Aurum807/mi-hyperconnect-lite` 最新 Release；
2. 对比 `PKGBUILD` 里的 `pkgver`，发现新版本时下载对应 tag 源码归档；
3. 计算 SHA-256，更新 `PKGBUILD`（`pkgver`、`_upstream_tag`、`pkgrel`、`sha256sums`）与 `.SRCINFO`；
4. 提交推送，然后触发打包工作流。

## GitHub Actions 自动打包

`.github/workflows/build.yml` 在 push / PR / tag / 手动触发时运行：

- 使用 `ubuntu-24.04-arm` 原生 ARM64 runner；
- 下载 Arch Linux ARM aarch64 rootfs，在 chroot 中安装 `PKGBUILD` 声明的依赖并执行 `makepkg`；
- 上传安装包与 `SHA256SUMS` 作为 workflow artifact（保留 30 天）；
- 在推送 `v*` tag 或手动触发 `release=true` 时，自动创建 GitHub Release 并附加安装包。

## 备注

- AUR 目前没有 `mi-hyperconnect-lite` 相关包；如需要提交 AUR，可直接以本仓库的 `PKGBUILD` 与 `.SRCINFO` 为基线。
- 上游 Linux 端不支持 Windows 专属的 5 GHz Wi-Fi Direct SoftAP 与 `IP_UNICAST_IF` 绕过代理，仅使用局域网模式。
- 官方原版若安装在同机（Wine/双系统端口冲突）建议停用；Linux 下无官方服务冲突。
