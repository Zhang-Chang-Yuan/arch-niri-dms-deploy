# Firefox 与默认浏览器

## 1. 安装 Firefox

```bash
sudo pacman -S --needed firefox
```

## 2. 备份 mimeapps 配置

```bash
[ -f ~/.config/mimeapps.list ] && cp -n ~/.config/mimeapps.list ~/.config/mimeapps.list.bak
```

## 3. 设置 Firefox 为默认浏览器

```bash
xdg-mime default firefox.desktop x-scheme-handler/http x-scheme-handler/https text/html application/xhtml+xml
grep -q '默认浏览器：Firefox' ~/.config/mimeapps.list || sed -i '/^\[Default Applications\]/i##############################\n# 默认浏览器：Firefox\n##############################' ~/.config/mimeapps.list
```
