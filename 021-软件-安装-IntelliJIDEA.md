# IntelliJ IDEA Ultimate

## 1. 卸载 Arch 官方 OSS 版本

```bash
# 先退出正在运行的 IntelliJ IDEA（关闭所有窗口），再卸载当前通过 pacman 安装的 intellij-idea-oss（Arch extra，2026.3.1）
# 该包的文件位于 /usr/bin/idea、/usr/share/idea、/usr/share/applications/idea.desktop 与 /usr/share/icons/hicolor；卸载不会删除 ~/.config/JetBrains/IdeaIC2026.3 等用户配置与缓存，Ultimate 使用独立的 IntelliJIdea2026.3 目录
sudo pacman -Rns intellij-idea-oss
```

## 2. 安装 JetBrains 官方 Ultimate 安装包

```bash
# 版本号以 JetBrains 最新稳定版为准（当前 2026.3.2，build IU-263.9005.84，官方 linux-x86_64 tar.gz，约 1.78 GB，内置 JBR 25）
# 版本信息来自 https://data.services.jetbrains.com/products/releases?code=IIU&latest=true&type=release（code=IIU 即 IntelliJ IDEA Ultimate）
V=2026.3.2
curl -L --retry 3 -o "/tmp/idea-$V.tar.gz" "https://download.jetbrains.com/idea/idea-$V.tar.gz"

# AGENT 1.7：程序本体统一安装到 /opt，不使用 AUR；单版本应用直接使用 /opt/intellij-idea，不加版本后缀；压缩包顶层目录 idea-IU-263.9005.84 用 --strip-components=1 平铺，不再嵌套版本目录
sudo rm -rf /opt/intellij-idea
sudo mkdir -p /opt/intellij-idea
sudo tar -xzf "/tmp/idea-$V.tar.gz" -C /opt/intellij-idea --strip-components=1
sudo chown -R root:root /opt/intellij-idea
rm -f "/tmp/idea-$V.tar.gz"
```

## 3. 安装启动命令、桌面入口与图标

```bash
# 启动命令 /usr/local/bin/idea 指向官方安装目录的 native 启动器 /opt/intellij-idea/bin/idea（不是 bin/idea.sh）
cat > /tmp/idea <<'EOF'
#!/bin/sh
exec /opt/intellij-idea/bin/idea "$@"
EOF
sudo install -Dm755 /tmp/idea /usr/local/bin/idea
rm -f /tmp/idea

# 桌面入口安装在用户级 ~/.local/share/applications（DMS 启动器扫描用户级 desktop 条目）；desktop 文件名保持 idea.desktop，启动器按 desktop ID 自动把名称更新为 IntelliJ IDEA Ultimate
[ -f ~/.local/share/applications/idea.desktop ] && cp -n ~/.local/share/applications/idea.desktop ~/.local/share/applications/idea.desktop.bak
cat > ~/.local/share/applications/idea.desktop <<'EOF'
##############################
# IntelliJ IDEA Ultimate：官方安装包（/opt/intellij-idea）启动入口
##############################
[Desktop Entry]
Version=1.0
Type=Application
Name=IntelliJ IDEA Ultimate
Comment=Develop with pleasure!
Exec=idea %f
Icon=idea
Terminal=false
StartupNotify=true
StartupWMClass=jetbrains-idea
Categories=Development;IDE;Java;
EOF

# 图标取自官方包 bin/ 目录：可缩放 SVG 与 128x128 PNG 同时安装到用户级 hicolor 主题
install -Dm644 /opt/intellij-idea/bin/idea.svg ~/.local/share/icons/hicolor/scalable/apps/idea.svg
install -Dm644 /opt/intellij-idea/bin/idea.png ~/.local/share/icons/hicolor/128x128/apps/idea.png
gtk-update-icon-cache -q -t ~/.local/share/icons/hicolor
update-desktop-database ~/.local/share/applications
```

## 4. 安装 GitHub 激活方案

```bash
# 激活方案取自 GitHub liyangxu1/keyrun（部署时 commit c3ed867，2026-12-19；ja-netfilter 2025.3.0 与预生成 idea.key，仅作本地学习/研究使用）
# 上游 install.sh 默认把 ja-netfilter 放在 ~/.jb_run 并用交互式脚本写入配置；这里按 AGENT 1.7 把程序本体统一平铺安装到 /opt/ja-netfilter，配置文件手动写入
git clone --depth=1 https://github.com/liyangxu1/keyrun.git /tmp/keyrun
sudo rm -rf /opt/ja-netfilter
sudo mkdir -p /opt/ja-netfilter
sudo cp -a /tmp/keyrun/ja-netfilter/. /opt/ja-netfilter/
sudo chown -R root:root /opt/ja-netfilter
```

## 5. 配置激活与用户级 vmoptions

```bash
# JetBrains 用户配置目录：IntelliJIdea2026.3（由官方包 product-info.json 的 dataDirectoryName 确定；升级到新的大版本时目录名会变化）
CFG="$HOME/.config/JetBrains/IntelliJIdea2026.3"
mkdir -p "$CFG"

# AGENT 1.5：修改已有配置前先备份（首次部署时这些文件均不存在，不会产生 .bak；-n 避免覆盖已有 .bak）
for f in idea64.vmoptions jetbrains_client64.vmoptions idea.key disabled_plugins.txt; do
  [ -f "$CFG/$f" ] && cp -n "$CFG/$f" "$CFG/$f.bak"
done

# 主 IDE 进程通过用户级 idea64.vmoptions 加载 ja-netfilter；.vmoptions 支持 # 注释，官方启动脚本会过滤 ^# 行
cat > "$CFG/idea64.vmoptions" <<'EOF'
##############################
# 激活：ja-netfilter Java Agent（GitHub keyrun 方案的本地许可证校验拦截）
##############################
-javaagent:/opt/ja-netfilter/ja-netfilter.jar
EOF

# 新版 IDE 的许可证客户端进程由 bin/jetbrains_client.sh 启动，读取用户级 jetbrains_client64.vmoptions（注意带 64 后缀），同样加载 ja-netfilter
cat > "$CFG/jetbrains_client64.vmoptions" <<'EOF'
##############################
# 激活：jetbrains_client 进程加载 ja-netfilter，保证许可证客户端同样被拦截
##############################
-javaagent:/opt/ja-netfilter/ja-netfilter.jar
EOF

# 预生成的许可证文件：IntelliJ IDEA Ultimate 产品码为 II（keyrun 的 licenses/idea.key 包含 II/PCWMP/PSI，有效期 2099-12-31）
cp /tmp/keyrun/licenses/idea.key "$CFG/idea.key"
chmod 600 "$CFG/idea.key"
rm -rf /tmp/keyrun

# 若旧配置的 disabled_plugins.txt 中存在 com.intellij.modules.ultimate，删除该行，避免 Ultimate 模块被禁用（文件不存在时跳过）
[ -f "$CFG/disabled_plugins.txt" ] && sed -i '/^com.intellij.modules.ultimate$/d' "$CFG/disabled_plugins.txt"
```

## 6. 启动 IntelliJ IDEA Ultimate

```bash
# 首次启动会弹出“语言和区域”与“用户协议”对话框：语言选 Chinese (Simplified) 中文语言包、区域选 中国大陆，勾选接受《用户协议》并继续
# 激活生效后，“帮助 → 管理订阅”显示：Ultimate 订阅，签发给 keyrun，有效期至 2099/12/31，许可证 ID 199BBA2B45
# 项目 SDK 可选 8/11/21/25（IDEA 自动识别 /usr/lib/jvm）；Maven 默认用内置版本，可在 Settings → Build Tools → Maven 改为系统 /usr/bin/mvn
idea
```

## 7. 更新 IntelliJ IDEA

```bash
# 官方 tar 包不随 pacman 更新；升级前先退出正在运行的 IDEA，再下载新版本并替换 /opt/intellij-idea（用户配置、idea.key 与 /opt/ja-netfilter 保留）
# 仅 2026.3.x 小版本升级时配置目录 IntelliJIdea2026.3 不变；跨主版本（如 2027.1）时，按新包 product-info.json 的 dataDirectoryName 新建配置目录，并把第 5 节的 vmoptions 与 idea.key 复制过去
V=2026.3.2
curl -L --retry 3 -o "/tmp/idea-$V.tar.gz" "https://download.jetbrains.com/idea/idea-$V.tar.gz"
sudo rm -rf /opt/intellij-idea
sudo mkdir -p /opt/intellij-idea
sudo tar -xzf "/tmp/idea-$V.tar.gz" -C /opt/intellij-idea --strip-components=1
sudo chown -R root:root /opt/intellij-idea
rm -f "/tmp/idea-$V.tar.gz"
```
