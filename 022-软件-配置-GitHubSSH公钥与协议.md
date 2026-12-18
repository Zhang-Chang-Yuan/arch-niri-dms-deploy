# GitHub SSH 公钥与协议

## 1. 申请 SSH 公钥管理权限

```bash
gh auth refresh -h github.com -s admin:public_key
```

## 2. 上传公钥到 GitHub

```bash
gh ssh-key add ~/.ssh/id_ed25519.pub --title "$(uname -n)"
```

## 3. 切换 git 协议为 SSH

```bash
gh config set git_protocol ssh
```
