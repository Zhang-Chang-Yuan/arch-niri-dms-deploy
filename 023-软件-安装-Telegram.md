# Telegram

## 1. 安装 Telegram Desktop

```bash
# Telegram Desktop：Arch 官方 extra 包 telegram-desktop（Official Telegram Desktop client，当前 7.5.4-1；自带 /usr/bin/Telegram、/usr/share/applications/org.telegram.desktop.desktop 与 org.telegram.desktop 图标，无需自建启动器入口）
# 依赖 Qt6/ffmpeg/openal 等，Qt6 原生 Wayland 运行（App ID org.telegram.desktop），DMS 状态栏托盘图标可用；可选依赖 crow-translate/geoclue/webkit 未安装，不影响聊天
# 若安装时镜像返回 404 或找不到包（仓库数据库较旧时旧版本已从镜像下架），先 sudo pacman -Sy 刷新数据库再执行；本次即从 7.5.3-1 刷新为 7.5.4-1
sudo pacman -S --needed telegram-desktop
```

## 2. 启动 Telegram

```bash
# 也可从 DMS 启动器打开（org.telegram.desktop.desktop）；数据目录为 ~/.local/share/TelegramDesktop（tdata 与 log.txt）
# 首次启动为欢迎/登录界面，界面语言为简体中文（设置 → 语言 可改），需输入手机号并输入 Telegram 发来的登录码登录
# 网络：Telegram 读取本机系统代理环境变量（ALL_PROXY/HTTP(S)_PROXY=127.0.0.1:7890，见 028）经 mihomo 连接 Telegram DC；设置 → 连接类型 保持“默认（已使用 TCP 连接）”即可，无需在应用内单独配置代理
Telegram
```
