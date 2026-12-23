# DataGrip

## 1. 安装 DataGrip 官方安装包

```bash
# 版本号以 JetBrains 最新稳定版为准（当前 2026.3.2，build DB-263.9005.88，官方 linux-x86_64 tar.gz，约 1.28 GB，内置 JBR 25）
# 版本信息来自 https://data.services.jetbrains.com/products/releases?code=DG&latest=true&type=release（code=DG 即 DataGrip）
V=2026.3.2
curl -L --retry 3 -o "/tmp/datagrip-$V.tar.gz" "https://download.jetbrains.com/datagrip/datagrip-$V.tar.gz"

# AGENT 1.7：程序本体统一安装到 /opt，不使用 AUR；单版本应用直接使用 /opt/datagrip，不加版本后缀；压缩包顶层目录 DataGrip-2026.3.2 用 --strip-components=1 平铺，不再嵌套版本目录
sudo rm -rf /opt/datagrip
sudo mkdir -p /opt/datagrip
sudo tar -xzf "/tmp/datagrip-$V.tar.gz" -C /opt/datagrip --strip-components=1
sudo chown -R root:root /opt/datagrip
rm -f "/tmp/datagrip-$V.tar.gz"
```

## 2. 安装启动命令、桌面入口与图标

```bash
# 启动命令 /usr/local/bin/datagrip 指向官方安装目录的 native 启动器 /opt/datagrip/bin/datagrip（不是 bin/datagrip.sh）
cat > /tmp/datagrip <<'EOF'
#!/bin/sh
exec /opt/datagrip/bin/datagrip "$@"
EOF
sudo install -Dm755 /tmp/datagrip /usr/local/bin/datagrip
rm -f /tmp/datagrip

# 桌面入口安装在用户级 ~/.local/share/applications（DMS 启动器扫描用户级 desktop 条目）；desktop 文件名 datagrip.desktop 与启动命令同名
[ -f ~/.local/share/applications/datagrip.desktop ] && cp -n ~/.local/share/applications/datagrip.desktop ~/.local/share/applications/datagrip.desktop.bak
cat > ~/.local/share/applications/datagrip.desktop <<'EOF'
##############################
# DataGrip：官方安装包（/opt/datagrip）启动入口
##############################
[Desktop Entry]
Version=1.0
Type=Application
Name=DataGrip
Comment=Database IDE
Exec=datagrip %f
Icon=datagrip
Terminal=false
StartupNotify=true
StartupWMClass=jetbrains-datagrip
Categories=Development;IDE;
EOF

# 图标取自官方包 bin/ 目录：可缩放 SVG 与 128x128 PNG 同时安装到用户级 hicolor 主题
install -Dm644 /opt/datagrip/bin/datagrip.svg ~/.local/share/icons/hicolor/scalable/apps/datagrip.svg
install -Dm644 /opt/datagrip/bin/datagrip.png ~/.local/share/icons/hicolor/128x128/apps/datagrip.png
gtk-update-icon-cache -q -t ~/.local/share/icons/hicolor
update-desktop-database ~/.local/share/applications
```

## 3. 配置激活与用户级 vmoptions

```bash
# 激活方案与 021 的 IntelliJ IDEA 相同：复用已安装的 /opt/ja-netfilter（ja-netfilter 2025.3.0 + keyrun 配置，部署时 commit c3ed867）；尚未安装时先执行 021 第 4 节
# 仅从 keyrun 仓库取 DataGrip 预生成许可证（licenses/datagrip.key，产品码 DB/PSI/PDB，有效期 2099-12-31）
git clone --depth=1 https://github.com/liyangxu1/keyrun.git /tmp/keyrun

# JetBrains 用户配置目录：DataGrip2026.3（由官方包 product-info.json 的 dataDirectoryName 确定；升级到新的大版本时目录名会变化）
CFG="$HOME/.config/JetBrains/DataGrip2026.3"
mkdir -p "$CFG"

# AGENT 1.5：修改已有配置前先备份（首次部署时这些文件均不存在，不会产生 .bak；-n 避免覆盖已有 .bak）
for f in datagrip64.vmoptions jetbrains_client64.vmoptions datagrip.key; do
  [ -f "$CFG/$f" ] && cp -n "$CFG/$f" "$CFG/$f.bak"
done

# 主 IDE 进程通过用户级 datagrip64.vmoptions 加载 ja-netfilter；.vmoptions 支持 # 注释，官方启动脚本会过滤 ^# 行
cat > "$CFG/datagrip64.vmoptions" <<'EOF'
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

# DataGrip 产品码为 DB，许可证文件名为 datagrip.key
cp /tmp/keyrun/licenses/datagrip.key "$CFG/datagrip.key"
chmod 600 "$CFG/datagrip.key"
rm -rf /tmp/keyrun
```

## 4. 启动 DataGrip

```bash
# 本机界面已启用中文（简体）语言包；首次启动若弹出语言/区域或用户协议对话框，按界面提示确认
# 激活生效后，“帮助 → 注册...”打开的“管理许可证”显示：DataGrip，签发给 keyrun，有效期至 2099/12/31，许可证 ID 4560DA3DC0
datagrip
```

## 5. 更新 DataGrip

```bash
# 官方 tar 包不随 pacman 更新；升级前先退出正在运行的 DataGrip，再下载新版本并替换 /opt/datagrip（用户配置、datagrip.key 与 /opt/ja-netfilter 保留）
# 仅 2026.3.x 小版本升级时配置目录 DataGrip2026.3 不变；跨主版本（如 2027.1）时，按新包 product-info.json 的 dataDirectoryName 新建配置目录，并把第 3 节的 vmoptions 与 datagrip.key 复制过去
V=2026.3.2
curl -L --retry 3 -o "/tmp/datagrip-$V.tar.gz" "https://download.jetbrains.com/datagrip/datagrip-$V.tar.gz"
sudo rm -rf /opt/datagrip
sudo mkdir -p /opt/datagrip
sudo tar -xzf "/tmp/datagrip-$V.tar.gz" -C /opt/datagrip --strip-components=1
sudo chown -R root:root /opt/datagrip
rm -f "/tmp/datagrip-$V.tar.gz"
```
