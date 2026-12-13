# Blender 5.2 与 4.5

## 1. 下载 LTS 版本

```bash
# 版本号取对应 LTS 线最后一个发布版本，使用国内镜像
curl -L --retry 3 -o /tmp/blender-5.2.5-linux-x64.tar.xz "https://mirrors.aliyun.com/blender/release/Blender5.2/blender-5.2.5-linux-x64.tar.xz"
curl -L --retry 3 -o /tmp/blender-4.5.17-linux-x64.tar.xz "https://mirrors.aliyun.com/blender/release/Blender4.5/blender-4.5.17-linux-x64.tar.xz"
```

## 2. 安装 Blender 5.2 到 /opt/blender-5

```bash
sudo mkdir -p /opt/blender-5
sudo tar -xf /tmp/blender-5.2.5-linux-x64.tar.xz -C /opt/blender-5 --strip-components=1
sudo chown -R root:root /opt/blender-5
printf '#!/bin/sh\nexec /opt/blender-5/blender "$@"\n' > /tmp/blender-5
sudo install -Dm755 /tmp/blender-5 /usr/local/bin/blender-5
```

## 3. 安装 Blender 4.5 到 /opt/blender-4

```bash
sudo mkdir -p /opt/blender-4
sudo tar -xf /tmp/blender-4.5.17-linux-x64.tar.xz -C /opt/blender-4 --strip-components=1
sudo chown -R root:root /opt/blender-4
printf '#!/bin/sh\nexec /opt/blender-4/blender "$@"\n' > /tmp/blender-4
sudo install -Dm755 /tmp/blender-4 /usr/local/bin/blender-4
```

## 4. 安装图标

```bash
install -Dm644 /opt/blender-5/blender.svg ~/.local/share/icons/hicolor/scalable/apps/blender.svg
```

## 5. 创建桌面入口

```bash
cat > /tmp/blender-5.desktop <<'EOF'
##############################
# Blender 5.2 LTS（5.2.x 最后版本）
##############################
[Desktop Entry]
Name=Blender 5.2 LTS
GenericName=3D modeler
Comment=3D modeling, animation, rendering and post-production
Exec=blender-5 %f
Icon=blender
Terminal=false
Type=Application
PrefersNonDefaultGPU=true
Categories=Graphics;3DGraphics;
MimeType=application/x-blender;
EOF
install -Dm644 /tmp/blender-5.desktop ~/.local/share/applications/blender-5.desktop
cat > /tmp/blender-4.desktop <<'EOF'
##############################
# Blender 4.5 LTS（4.5.x 最后版本）
##############################
[Desktop Entry]
Name=Blender 4.5 LTS
GenericName=3D modeler
Comment=3D modeling, animation, rendering and post-production
Exec=blender-4 %f
Icon=blender
Terminal=false
Type=Application
PrefersNonDefaultGPU=true
Categories=Graphics;3DGraphics;
MimeType=application/x-blender;
EOF
install -Dm644 /tmp/blender-4.desktop ~/.local/share/applications/blender-4.desktop
update-desktop-database ~/.local/share/applications
```

## 6. 清理安装文件

```bash
rm -f /tmp/blender-5.2.5-linux-x64.tar.xz /tmp/blender-4.5.17-linux-x64.tar.xz /tmp/blender-5 /tmp/blender-4 /tmp/blender-5.desktop /tmp/blender-4.desktop
```
