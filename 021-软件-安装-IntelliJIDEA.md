# IntelliJ IDEA

## 1. 安装 IntelliJ IDEA

```bash
# Arch 官方 extra 包 intellij-idea-oss：OSS/Community 版最新稳定版（当前 2026.3.1，提供 intellij-idea-community-edition）
# 包内自带 /usr/bin/idea、/usr/share/applications/idea.desktop 与 idea 图标，无需自建启动器入口；运行时使用内置 JBR
# 依赖 java-environment-openjdk=21（JDK 21 已在 002 基础工具包安装）；项目 SDK 可在 Project Structure → SDKs 中选择 8/11/21/25（IDEA 自动识别 /usr/lib/jvm）
# Maven 已在 002 安装（/usr/bin/mvn）；IDEA 默认使用内置 Maven，可在 Settings → Build Tools → Maven 改为系统 Maven
# Ultimate 为付费版，不在 Arch 官方仓库；如需 Ultimate 需使用 JetBrains 官方安装包并自备授权
sudo pacman -S --needed intellij-idea-oss
```

## 2. 更新 IntelliJ IDEA

```bash
# 跟随 Arch 官方仓库更新到最新版 OSS
sudo pacman -Syu intellij-idea-oss
```
