# Git 用户名与 SSH 密钥

## 1. 备份 git 配置

```bash
[ -f ~/.gitconfig ] && cp -n ~/.gitconfig ~/.gitconfig.bak
```

## 2. 设置用户名与邮箱

```bash
git config --global user.name "Orin"
git config --global user.email "ChangYuan-Zhang@aliyun.com"
```

## 3. 生成 SSH 密钥

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
[ -f ~/.ssh/id_ed25519 ] || ssh-keygen -t ed25519 -C "ChangYuan-Zhang@aliyun.com" -f ~/.ssh/id_ed25519 -N ""
```
