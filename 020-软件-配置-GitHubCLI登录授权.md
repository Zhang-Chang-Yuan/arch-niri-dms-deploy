# GitHub CLI 登录授权

## 1. 备份 gh 凭据配置

```bash
[ -f ~/.config/gh/hosts.yml ] && cp -n ~/.config/gh/hosts.yml ~/.config/gh/hosts.yml.bak
```

## 2. 登录 GitHub 账号

```bash
gh auth login --hostname github.com --git-protocol https --web --skip-ssh-key
```

## 3. 配置 git 凭据助手

```bash
gh auth setup-git
```
