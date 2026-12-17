# Debian / Ubuntu 配置备忘

## 基础软件和 Git

```bash
sudo apt update
sudo apt install fish vim git tig python-is-python3 wget curl tmux autossh silversearcher-ag locate ntpsec-ntpdate \
  cmake build-essential mpv fonts-deva-extra
sudo apt install chromium
```

Debian 可用 APT 安装 Chromium。Ubuntu 上可以用 `sudo snap install chromium`。运行依赖 FUSE 2 的 AppImage 时，Debian 12 安装 `libfuse2`，Debian 13 和 Ubuntu 24.04 起安装 `libfuse2t64`。

```bash
git config --global core.editor vim
git config --global alias.hist \
  "log --pretty=format:'%C(yellow)[%ad]%C(reset) %C(green)[%h]%C(reset) | %s %C(bold cyan)[%an]%C(reset) %C(blue)%d%C(reset)' --graph --date=short"
git config --global user.name "Wentao Liu"
git config --global user.email "wentao.liu.zero@outlook.com"
git config --global core.filemode false
```

`git hist` 以提交图查看历史。换用其他 Git 身份时，修改 `user.name` 和 `user.email`。

## Shell、终端和编辑器

### fish 和 Oh My Fish

```bash
curl -fsSL https://raw.githubusercontent.com/oh-my-fish/oh-my-fish/master/bin/install | fish
curl -fsSL https://raw.githubusercontent.com/w3ntao/install-omf-theme/refs/heads/main/install.sh | bash
```

打开 fish 后运行 `omf theme omega`。也可以选 `one-clearance`、`lambda` 或 `clearance`。[Oh My Fish](https://github.com/oh-my-fish/oh-my-fish) · [omega](https://github.com/w3ntao/omega) · [one-clearance](https://github.com/w3ntao/one-clearance)

终端可选 Hyper 或 Warp，Windows 上可用 Windows Terminal。[Hyper](https://hyper.is/) · [Warp](https://www.warp.dev/)

### 字体

- 等宽字体可选 JetBrains Mono（`sudo apt install fonts-jetbrains-mono`）、Nerd Fonts 或个人字体仓库中的字体。[Nerd Fonts](https://www.nerdfonts.com/font-downloads) · [w3ntao/fonts](https://github.com/w3ntao/fonts)
- 非等宽字体可选 Titillium Web、Linux Libertine 和 Linux Biolinum。[Titillium Web](https://fonts.google.com/specimen/Titillium+Web) · [Linux Libertine](https://www.dafont.com/linux-libertine.font) · [Linux Biolinum](https://www.dafont.com/linux-biolinum.font)

安装个人字体仓库中的字体。

```bash
curl -fsSL https://raw.githubusercontent.com/w3ntao/fonts/refs/heads/master/install.sh | bash
```

### 编辑器主题和插件

- VS Code 可选 Monokai Unified、Monokai++ 或 Monokai Vibrant，插件可选 Rainbow Brackets 和 indent-rainbow。[Monokai Vibrant](https://marketplace.visualstudio.com/items?itemName=s3gf4ult.monokai-vibrant)
- JetBrains IDE 可用 Monokai Pro 的 Classic 或 Filter Spectrum 主题，以及 Rainbow Brackets 插件。[Monokai Pro](https://plugins.jetbrains.com/plugin/13643-monokai-pro-theme)

## GNOME 桌面

### sync time
$ sudo apt install -y ntpsec-ntpdate
$ sudo ntpdate pool.ntp.org

### Linux / Windows dual boot time sync
$ sudo timedatectl set-local-rtc 1 --adjust-system-clock

### 切换到 Xorg

遇到原配置记录的 30 FPS 锁帧时，可以在提供 Xorg 会话的系统上切换。

- Debian GNOME 注销后，在登录界面选中账号，从右下角齿轮选择 **GNOME on Xorg**，再登录。
- Ubuntu GDM 可编辑 `/etc/gdm3/custom.conf`，在 `[daemon]` 下启用 `WaylandEnable=false`，然后重启。[Ubuntu 切换到 Xorg](https://askubuntu.com/questions/961304/how-do-you-switch-from-wayland-back-to-xorg-in-ubuntu-17-10)

### 禁止gnome睡眠

在 GNOME“设置 → 电源”中关闭“自动挂起”。这个选项适用于当前用户登录后的桌面会话。要让系统在登录界面和其他用户会话中也不进入睡眠，可屏蔽 systemd 的睡眠目标。

```bash
sudo systemctl mask --now sleep.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
```

检查时，各目标应显示 `Loaded: masked`。

```bash
systemctl status sleep.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
```

还可以配置 systemd-logind 忽略空闲、合盖以及挂起/休眠按键操作。该配置在系统启动时生效，适用于登录界面和所有用户会话。它补充睡眠目标屏蔽，不能替代上面的屏蔽操作。

```bash
sudo install -d -m 0755 /etc/systemd/logind.conf.d
sudo tee /etc/systemd/logind.conf.d/90-never-sleep.conf >/dev/null <<'EOF'
[Login]
IdleAction=ignore
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
HandleSuspendKey=ignore
HandleSuspendKeyLongPress=ignore
HandleHibernateKey=ignore
HandleHibernateKeyLongPress=ignore
EOF
sudo systemctl reload systemd-logind
```

恢复睡眠功能时，解除屏蔽。

```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
```

如果创建了上面的 logind 配置，也要移除它并重新加载 logind，以恢复合盖和按键的默认行为。

```bash
sudo rm /etc/systemd/logind.conf.d/90-never-sleep.conf
sudo systemctl reload systemd-logind
```

也可以为当前用户关闭 GNOME 的交流电和电池供电自动挂起策略。多用户系统需要每个用户分别设置。

```bash
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type 'nothing'
```

屏幕仍可关闭或变暗，这不代表电脑进入睡眠。

### Fcitx5 拼音

```bash
sudo apt install fcitx5 fcitx5-chinese-addons fonts-noto-cjk
```

在 `/etc/environment` 加入以下设置，重新登录后在 Fcitx5 配置里添加拼音。[Fcitx5 配置参考](https://muzing.top/posts/3fc249cf)

```ini
XMODIFIERS=@im=fcitx
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
```

constantinople 上的 Fcitx5 拼音候选词纵向排列，候选框、菜单和托盘字体大小为 16 磅。编辑 `~/.config/fcitx5/conf/classicui.conf`，设置以下项目，然后重启 Fcitx5。

```ini
Vertical Candidate List=True
Font="Sans Serif 16"
MenuFont="Sans Serif 16"
TrayFont="Sans Serif 16"
```

每页候选词数量由 `~/.config/fcitx5/conf/pinyin.conf` 中的 `PageSize` 配置。constantinople 当前设为 9 个。

```ini
PageSize=9
```

### 扩展和窗口切换

- 安装 gTile 管理平铺窗口。[gTile](https://extensions.gnome.org/extension/28/gtile)
- 要让 `Alt+Tab` 逐个切换窗口，在 GNOME 键盘快捷键里将它绑定到 **切换窗口**。[Alt+Tab 配置](https://superuser.com/questions/394376/how-to-prevent-gnome-shells-alttab-from-grouping-windows-from-similar-apps):
  1. go to settings > devices > keyboard
  2. look for the keyboard shortcut for "Switch windows"
  3. set this to the shortcut Alt+Tab (this will overwrite the old shortcut)

- 恢复 Dropbox 托盘图标时，停用 TopIcons Plus，安装 `gnome-shell-extension-appindicator`，启用 AppIndicator 扩展后重新登录。[AppIndicator 扩展](https://github.com/ubuntu/gnome-shell-extension-appindicator)

## NVIDIA 驱动和 CUDA

先安装当前内核对应的头文件，再按 NVIDIA 下载页选择发行版、版本和架构，照页面步骤配置仓库并安装驱动和 CUDA Toolkit。[NVIDIA CUDA 下载](https://developer.nvidia.com/cuda-downloads?target_os=Linux)

```bash
sudo apt install "linux-headers-$(uname -r)"
```

安装完成后，如需在 fish 中使用 CUDA 命令，将其加入路径。

```fish
fish_add_path /usr/local/cuda/bin
```

## 固件更新

在 Ubuntu 上用 `fwupd` 检查并安装设备固件更新。[命令行固件升级参考](https://askubuntu.com/questions/1394105/how-can-i-upgrade-my-device-firmware-from-the-command-line)

```bash
sudo apt update
sudo apt install fwupd
fwupdmgr refresh --force
fwupdmgr get-updates
fwupdmgr update
```

## Dropbox 同步

```bash
sudo apt install nautilus-dropbox
```

若图形安装器卡住，可按参考步骤从命令行安装 Dropbox Headless。[Dropbox Headless 安装参考](https://askubuntu.com/questions/154671/dropbox-install-stuck-at-99-how-do-i-fix-it-and-any-dpkg-errors)
