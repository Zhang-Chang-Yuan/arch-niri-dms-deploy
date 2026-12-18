# greeter 首次启动非中文

## 1. 备份 greeter 翻译文件

```bash
# greeter UI 在首次启动时解包到缓存目录，取其中最新的版本目录
SHELL_DIR=$(sudo sh -c 'ls -td /var/cache/dms-greeter/.cache/dms-greeter-shell/*/ | head -1')
sudo cp "${SHELL_DIR}translations/poexports/zh_CN.json" "${SHELL_DIR}translations/poexports/zh_CN.json.bak"
```

## 2. 写入完整中文翻译

```bash
# dms-greeter 2.1.2 内置的 zh_CN 词条大量为空，导致密码框、用户名框等仍显示英文；此处补全
# JSON 不支持注释，故本文件的用途只在此说明
sudo tee "${SHELL_DIR}translations/poexports/zh_CN.json" >/dev/null <<'EOF'
{
  "Authenticating...": {
    "Authenticating...": "正在验证…"
  },
  "Authentication error - try again": {
    "Authentication error - try again": "身份验证出错，请重试"
  },
  "Authentication failed - attempt %1 of %2": {
    "Authentication failed - attempt %1 of %2": "身份验证失败（第 %1 次，共 %2 次）"
  },
  "Authentication failed - lockout can occur": {
    "Authentication failed - lockout can occur": "身份验证失败，账户可能被锁定"
  },
  "Authentication failed - try again": {
    "Authentication failed - try again": "身份验证失败，请重试"
  },
  "Auto-login": {
    "Auto-login": "自动登录"
  },
  "Awaiting face authentication": {
    "Awaiting face authentication": "等待人脸认证"
  },
  "Awaiting fingerprint authentication": {
    "Awaiting fingerprint authentication": "等待指纹认证"
  },
  "Awaiting fingerprint or security key authentication": {
    "Awaiting fingerprint or security key authentication": "等待指纹或安全密钥认证"
  },
  "Awaiting security key authentication": {
    "Awaiting security key authentication": "等待安全密钥认证"
  },
  "Back to user list": {
    "Back to user list": "返回用户列表"
  },
  "Face recognition": {
    "Face recognition": "人脸识别"
  },
  "Fingerprint": {
    "Fingerprint": "指纹"
  },
  "Hide password": {
    "Hide password": "隐藏密码"
  },
  "Keyboard": {
    "Keyboard": "键盘"
  },
  "Logging in...": {
    "Logging in...": "登录中…"
  },
  "Login": {
    "Login": "登录"
  },
  "Not listed?": {
    "Not listed?": "不在用户列表中？"
  },
  "Password...": {
    "Password...": "密码…"
  },
  "Power Options": {
    "Power Options": "电源选项"
  },
  "Security key": {
    "Security key": "安全密钥"
  },
  "Select user...": {
    "Select user...": "选择用户…"
  },
  "Show password": {
    "Show password": "显示密码"
  },
  "Too many failed attempts - account may be locked": {
    "Too many failed attempts - account may be locked": "失败次数过多，账户可能已被锁定"
  },
  "Username...": {
    "Username...": "用户名…"
  }
}
EOF
sudo chown greeter:greeter "${SHELL_DIR}translations/poexports/zh_CN.json"
```

## 3. 重启 greeter

```bash
# 会退出当前会话回到登录界面（也可重启系统）；
# dms-greeter 升级或缓存目录被清理后，需重新执行本文步骤
sudo systemctl restart greetd
```
