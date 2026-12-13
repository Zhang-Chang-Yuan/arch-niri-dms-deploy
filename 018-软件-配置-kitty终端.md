# kitty 终端配置

## 1. 备份 kitty 配置

```bash
cp -n ~/.config/kitty/kitty.conf ~/.config/kitty/kitty.conf.bak
```

## 2. 修复中文 locale 下的字体间距

```bash
cat >> ~/.config/kitty/kitty.conf <<'EOF'

##############################
# 字体：显式指定 JetBrains Mono，修复中文 locale 下字距过大
##############################
font_family JetBrains Mono
symbol_map U+2E80-U+2EFF,U+3000-U+303F,U+3400-U+4DBF,U+4E00-U+9FFF,U+F900-U+FAFF,U+FF00-U+FFEF Noto Sans Mono CJK SC
EOF
```

## 3. 设置 fish 为 kitty 默认 shell

```bash
cat >> ~/.config/kitty/kitty.conf <<'EOF'

##############################
# Shell：kitty 新窗口默认使用 fish
##############################
shell /usr/bin/fish
EOF
```

## 4. 热重载配置（不重启终端）

```bash
pkill -USR1 -x kitty
```
