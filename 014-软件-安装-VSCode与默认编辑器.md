# VS Code 与默认编辑器

## 1. 安装 VS Code

```bash
sudo pacman -S --needed code
```

## 2. 备份 mimeapps 配置

```bash
[ -f ~/.config/mimeapps.list ] && cp -n ~/.config/mimeapps.list ~/.config/mimeapps.list.bak
```

## 3. 创建 VS Code 桌面入口

```bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/code-oss.desktop <<'EOF'
##############################
# 默认编辑器：VS Code（Code - OSS）
##############################
[Desktop Entry]
Name=Code - OSS
GenericName=Text Editor
Exec=code-oss %F
Icon=com.visualstudio.code.oss
Type=Application
StartupNotify=false
StartupWMClass=code-oss
Categories=TextEditor;Development;IDE;
MimeType=text/plain;text/markdown;application/json;application/xml;
EOF
update-desktop-database ~/.local/share/applications
```

## 4. 设置默认编辑器

```bash
xdg-mime default code-oss.desktop text/plain text/markdown application/json application/xml
grep -q '默认编辑器：VS Code' ~/.config/mimeapps.list || sed -i '/^\[Default Applications\]/i##############################\n# 默认编辑器：VS Code\n##############################' ~/.config/mimeapps.list
```

## 5. 备份 niri 配置

```bash
cp -n ~/.config/niri/config.kdl ~/.config/niri/config.kdl.bak
```

## 6. 设置 niri 环境变量

```bash
sed -i '/^environment {/a\  //////////////////////////////\n  // 默认编辑器：VS Code\n  //////////////////////////////\n  EDITOR "code --wait"' ~/.config/niri/config.kdl
```

## 7. 安装中文语言包

```bash
# 语言包版本需与 VS Code 主版本兼容（当前 code 1.138.0 对应 1.131.0）
code --install-extension MS-CEINTL.vscode-language-pack-zh-hans@1.131.0
```

## 8. 设置中文界面

```bash
# 修改后需完全退出并重新打开 VS Code 生效
mkdir -p ~/.vscode-oss
[ -f ~/.vscode-oss/argv.json ] && cp -n ~/.vscode-oss/argv.json ~/.vscode-oss/argv.json.bak
python3 - <<'PY'
import json
import os
import re

path = os.path.expanduser("~/.vscode-oss/argv.json")
data = {}
if os.path.exists(path):
    text = re.sub(r'^\s*//.*$', '', open(path, encoding="utf-8").read(), flags=re.M)
    data = json.loads(text) if text.strip() else {}
data["locale"] = "zh-cn"
body = json.dumps(data, indent=4, ensure_ascii=False)
body = body.replace(
    '    "locale": "zh-cn"',
    '    // ##############################\n'
    '    // # 中文界面：简体中文语言包\n'
    '    // ##############################\n'
    '    "locale": "zh-cn"',
)
open(path, "w", encoding="utf-8").write(body + "\n")
PY
```

## 9. 禁用工作区信任

```bash
mkdir -p ~/.config/"Code - OSS"/User
[ -f ~/.config/"Code - OSS"/User/settings.json ] && cp -n ~/.config/"Code - OSS"/User/settings.json ~/.config/"Code - OSS"/User/settings.json.bak
cat > ~/.config/"Code - OSS"/User/settings.json <<'EOF'
{
    // ##############################
    // # 禁用工作区信任：打开文件夹不再询问
    // ##############################
    "security.workspace.trust.enabled": false
}
EOF
```
