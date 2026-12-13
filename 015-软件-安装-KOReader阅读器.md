# KOReader 阅读器

## 1. 下载发行版

```bash
# 版本号以 GitHub Releases 最新版为准
URL="https://github.com/koreader/koreader/releases/download/v2026.07/koreader-v2026.07-x86_64.AppImage"
curl -L --retry 3 -o /tmp/koreader-v2026.07-x86_64.AppImage "$URL"
```

## 2. 解包 AppImage

```bash
cd /tmp
chmod +x koreader-v2026.07-x86_64.AppImage
./koreader-v2026.07-x86_64.AppImage --appimage-extract
```

## 3. 安装到 /opt

```bash
sudo mkdir -p /opt/koreader
sudo cp -a /tmp/squashfs-root/. /opt/koreader/
sudo install -Dm755 /tmp/koreader-v2026.07-x86_64.AppImage /opt/koreader/koreader.AppImage
```

## 4. 创建启动脚本

```bash
printf '#!/bin/sh\nexec /opt/koreader/AppRun "$@"\n' > /tmp/koreader-wrapper
sudo install -Dm755 /tmp/koreader-wrapper /usr/local/bin/koreader
```

## 5. 安装图标

```bash
# DMS 启动器扫描用户目录，图标与桌面入口装到 ~/.local/share
install -Dm644 /opt/koreader/usr/share/icons/hicolor/512x512/apps/rocks.koreader.KOReader.png ~/.local/share/icons/hicolor/512x512/apps/rocks.koreader.KOReader.png
```

## 6. 创建桌面入口

```bash
cat > /tmp/rocks.koreader.koreader.desktop <<'EOF'
##############################
# KOReader 阅读器：GitHub 发行版安装到 /opt/koreader
##############################
[Desktop Entry]
Name=KOReader
Comment=Ebook reader
Exec=/usr/local/bin/koreader %u
Icon=rocks.koreader.KOReader
Terminal=false
Type=Application
Categories=Graphics;
MimeType=application/epub+zip;application/fb2;application/fb3;application/msword;application/oxps;application/pdf;application/rtf;application/tcr;application/vnd.amazon.mobi8-ebook;application/vnd.comicbook+tar;application/vnd.comicbook+zip;application/vnd.ms-htmlhelp;application/vnd.openxmlformats-officedocument.wordprocessingml.document;application/vnd.palm;application/x-cbz;application/x-chm;application/x-fb2;application/x-fb3;application/x-mobipocket-ebook;application/x-tar;application/xhtml+xml;application/xml;application/zip;image/djvu;image/gif;image/jp2;image/jpeg;image/jxr;image/png;image/svg+xml;image/tiff;image/vnd.djvu;image/vnd.ms-photo;image/x-djvu;image/x-portable-arbitrarymap;image/x-portable-bitmap;text/html;text/plain;
# Otherwise assumed incompatible with some mobile OSes
# See <https://puri.sm/posts/specify-form-factors-in-your-librem-5-apps/>
# and <https://github.com/koreader/koreader/issues/11118>
X-Purism-FormFactor=Workstation;Mobile;
X-AppImage-Version=v2026.07
EOF
install -Dm644 /tmp/rocks.koreader.koreader.desktop ~/.local/share/applications/rocks.koreader.koreader.desktop
update-desktop-database ~/.local/share/applications
```

## 7. 清理安装文件

```bash
rm -rf /tmp/squashfs-root /tmp/koreader-v2026.07-x86_64.AppImage /tmp/koreader-wrapper /tmp/rocks.koreader.koreader.desktop
```

## 8. 备份 mimeapps 配置

```bash
[ -f ~/.config/mimeapps.list ] && cp -n ~/.config/mimeapps.list ~/.config/mimeapps.list.bak
```

## 9. 设置默认阅读器

```bash
xdg-mime default rocks.koreader.koreader.desktop application/pdf application/epub+zip application/x-mobipocket-ebook application/vnd.amazon.mobi8-ebook application/vnd.palm application/fb2 application/x-fb2 application/fb3 application/x-fb3 application/vnd.comicbook+zip application/vnd.comicbook+tar application/x-cbz image/vnd.djvu image/djvu image/x-djvu application/x-chm application/vnd.ms-htmlhelp application/oxps application/tcr
grep -q '默认阅读器：KOReader' ~/.config/mimeapps.list || sed -i '/^\[Default Applications\]/i##############################\n# 默认阅读器：KOReader（/opt/koreader）\n##############################' ~/.config/mimeapps.list
```
