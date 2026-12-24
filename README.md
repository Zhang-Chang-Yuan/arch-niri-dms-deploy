# Arch Linux + niri + DMS 部署文档

个人 Arch Linux 笔记本的部署与配置文档集，记录从基础系统安装、桌面环境（niri + Dux Modular Shell）到常用软件与网络配置的完整过程。每篇文档以可执行的命令为主，已完成部署的步骤均经过实际验证。

## 目标环境

- 设备：HP OMEN 16-b0xxx 笔记本（Intel UHD + NVIDIA RTX 3050 Ti 双显卡）
- 系统：Arch Linux（UEFI + systemd-boot + UKI，btrfs 根分区，zram）
- 桌面：niri 26.04 + Dux Modular Shell（DMS）2.1.2 / Quickshell 0.3.2
- 其他：fcitx5 中文输入法、kitty 终端、fish shell、VS Code、Godot、Blender、mihomo 系统代理（TUN + 国内直连 + DMS 本地插件 mihomoProxy）、蓝牙/代理开关状态跨重启记录、Docker 容器环境（系统盘数据目录、镜像拉取走代理、容器经 TUN 分流）、Readest 阅读器、动漫壁纸与动态主题色（Wallhaven 4K 动漫图库 + 手动精品池 + DMS 原生轮播 + Matugen）、启动器无用图标隐藏（Qt V4L2、Fcitx 迁移向导、键盘布局查看器、OpenJDK Console/Shell）、JDK 8/11/21/25、Maven（阿里云 Central 镜像）、IntelliJ IDEA Ultimate、DataGrip（均为 JetBrains 官网安装包 + ja-netfilter 激活）、Telegram Desktop

## 文档组织规则

详细规则见 [AGENT.md](AGENT.md)，要点：

- 文件命名：`序号-分类1-分类2-标题.md`
- 分类1 排序：系统 > 硬件 > 桌面 > 软件 > 网络 > 安全；分类2 排序：安装 > 配置 > 使用 > 排错 > 维护
- 文档以命令为主，说明只写在命令上方注释中；不写验证与测试命令
- 修改系统配置前先备份；配置新增块使用统一注释横幅（30 个 `#`，JSON 等不支持注释的格式在文档中说明）

## 文档清单

| 序号 | 分类 | 标题 |
| --- | --- | --- |
| 001 | 系统/安装 | 基础系统安装 |
| 002 | 系统/安装 | 基础工具包 |
| 003 | 系统/安装 | 常用字体 |
| 004 | 系统/配置 | 系统语言设为中文 |
| 005 | 系统/配置 | 设置当前用户全名 |
| 006 | 系统/配置 | 笔记本待机与睡眠 |
| 007 | 硬件/安装 | 硬件驱动 |
| 008 | 硬件/配置 | 数据盘格式化与挂载 |
| 009 | 桌面/安装 | DMS桌面环境安装 |
| 010 | 桌面/安装 | 中文输入法 |
| 011 | 桌面/配置 | 动漫壁纸与主题色 |
| 012 | 桌面/配置 | 移除启动器无用图标 |
| 013 | 桌面/排错 | greeter首次启动非中文 |
| 014 | 软件/安装 | DeepSeekHarness |
| 015 | 软件/安装 | Firefox与默认浏览器 |
| 016 | 软件/安装 | VSCode与默认编辑器 |
| 017 | 软件/安装 | Godot3与4 |
| 018 | 软件/安装 | Blender5.2与4.5 |
| 019 | 软件/安装 | Docker容器环境 |
| 020 | 软件/安装 | 阅读器 |
| 021 | 软件/安装 | IntelliJIDEA |
| 022 | 软件/安装 | DataGrip |
| 023 | 软件/安装 | Telegram |
| 024 | 软件/配置 | kitty终端 |
| 025 | 软件/配置 | Git用户名与SSH密钥 |
| 026 | 软件/配置 | GitHubCLI登录授权 |
| 027 | 软件/配置 | GitHubSSH公钥与协议 |
| 028 | 网络/配置 | 系统代理 |

## 使用方式

1. 按序号顺序阅读与执行，前置步骤未完成时后续文档可能不适用
2. 文档中的命令针对上述目标环境编写，换用其他硬件/发行版时请自行调整
3. 涉及系统级修改（分区、引导、内核参数、systemd 服务等）的操作执行前请先备份并确认可回滚
4. 本仓库为个人部署记录，不保证适用于所有环境

## 目录结构

```text
.
├── AGENT.md                     # 文档编写与实施规则
├── README.md                    # 项目说明
└── NNN-分类1-分类2-标题.md       # 按规则编号的部署文档
```

## 说明

- 文档 `028-网络-配置-系统代理.md` 涉及私有代理节点与本地配置（mihomo TUN、国内直连、系统 DNS 与 DMS 本地插件）；仓库中已清空节点信息，本地部署时在 `~/.config/mihomo/nodes.yaml` 填写私有节点，不写入仓库
- DMS bar 代理图标由本地插件 mihomoProxy 提供（仅图标栏位、左键弹出原生面板），源码收录于 028 第 7 节
- 蓝牙与代理开关状态由 DMS 本地插件状态文件记录并在登录后恢复（蓝牙见 007 第 6 节、代理见 028 第 5/7 节）；蓝牙启动不自动上电，代理由 mihomo 服务启动后恢复
- 数据盘（当前挂载点 `/data`）仅存放用户自行管理的定档数据；部署文档中的应用、镜像、容器、缓存、日志等运行数据均存放在系统盘，不写入或改动 `/data`（规则见 AGENT 1.8）
- Docker 容器环境见 019：数据存放在系统盘（Docker Root Dir `/var/lib/docker`，containerd 内容 `/var/lib/containerd`）；镜像拉取经 mihomo 代理，容器 DNS/出站经宿主 TUN 由 mihomo 规则分流；eno1 设为不参与 network-online 等待以避免阻塞 docker 启动；Docker 保持仅 root 控制（当前用户不加入 docker 组、不改 socket 属组，`docker`/`docker compose` 统一通过 `sudo` 执行）
- 阅读器 Readest 见 020：Arch `extra` 单包（自带 CEF、`com.bilingify.readest.desktop` 与 `readest` 图标；Linux 版经 XWayland 运行）；在用户级以相同 desktop ID 覆盖包内入口，补 `Exec=readest %U` 与文件 MIME，避免启动器出现重复入口；EPUB/PDF/MOBI/AZW3/FB2/CBZ 默认关联 Readest（`com.bilingify.readest.desktop`），TXT/Markdown/HTML 保留 VS Code/Firefox 默认；PDF 为 PDF.js 基础阅读，不支持 DjVu/CBR/可填写表单与写回 PDF 批注
- 动漫壁纸与主题色见 011：自动池为 Wallhaven 4K SFW 动漫收藏榜（仅 Anime 分类、16:9、3840x2160–5120x2880、≤16MB、收藏数降序随机页；本地目录 `~/.local/share/wallpapers/anime`，首批 24 张，systemd 用户定时器每周补充最多 8 张）；手动精品池为 `~/.local/share/wallpapers/anime-favorites`（Pixiv/Zerochan/Anime-Pictures 等自选 4K+ 16:9 图）；DMS 以 `~/.local/share/wallpapers` 为轮播目录递归随机切换（30 分钟、全屏/锁屏自动暂停）；主题色由 Matugen 按当前壁纸主色生成（`matugenSourceMode=dominant` 取 matugen 默认大面积主色；配色 `scheme-vibrant` 保留源色相并提高饱和度（更鲜艳；灰/白等中性主色可能偏蓝），避免 expressive 的色相旋转；深色界面，同步 kitty/GTK/Firefox/VS Code/fcitx5/niri 模板）；手动切换用 `dms ipc call wallpaper next`/`prev`
- 启动器无用图标隐藏见 012：在 `~/.local/share/applications/` 写入同 desktop ID 覆盖并设 `NoDisplay=true`，隐藏 `qv4l2`/`qvidcap`（v4l-utils 的 Qt V4L2 工具）、Fcitx 5 迁移向导与键盘布局查看器（fcitx5-configtool）及 OpenJDK 11/21/25 的 `jconsole`/`jshell`（JDK 8 无桌面入口；`java-java*-openjdk.desktop` 包内已 `NoDisplay=true` 并保留 jar 关联）；不卸载 `v4l-utils`/`fcitx5-configtool`/JDK、不改系统 desktop 文件；恢复显示见 012 第 4 节
- JDK 与 Maven 见 002：Arch 官方 OpenJDK 8/11/21/25 四版本并存，默认 JDK 21（`archlinux-java`）；Maven 3.10.2 使用系统默认 JDK，`~/.m2/settings.xml` 配置阿里云 Central 镜像并经本机 mihomo 代理 `127.0.0.1:7890` 访问（Java/Maven 不读取环境变量代理）
- IntelliJ IDEA Ultimate 见 021：先卸载 Arch 官方 `extra` 的 `intellij-idea-oss`，改用 JetBrains 官网安装包 `idea-2026.3.2.tar.gz`（IU 263.9005.84，内置 JBR 25，不依赖系统 JDK）平铺安装于 `/opt/intellij-idea`；启动命令 `/usr/local/bin/idea`，用户级 `~/.local/share/applications/idea.desktop` 与 hicolor 图标；激活使用 GitHub `liyangxu1/keyrun` 方案（`ja-netfilter` 2025.3.0 安装于 `/opt/ja-netfilter`，预生成 `idea.key` 与 `-javaagent` 配置写入 `~/.config/JetBrains/IntelliJIdea2026.3` 的 `idea64.vmoptions` 与 `jetbrains_client64.vmoptions`）；首次启动已选中文（简体）语言包与中国大陆区域；项目 SDK 可选 8/11/21/25，Maven 可用内置或系统 `/usr/bin/mvn`
- DataGrip 见 022：JetBrains 官网安装包 `datagrip-2026.3.2.tar.gz`（DB-263.9005.88，内置 JBR 25，不依赖系统 JDK）平铺安装于 `/opt/datagrip`；启动命令 `/usr/local/bin/datagrip`，用户级 `~/.local/share/applications/datagrip.desktop` 与 hicolor 图标；激活复用 021 的 `/opt/ja-netfilter` 与 keyrun 方案，预生成 `datagrip.key`（产品码 DB，许可证 ID 4560DA3DC0）与 `-javaagent` 配置写入 `~/.config/JetBrains/DataGrip2026.3` 的 `datagrip64.vmoptions` 与 `jetbrains_client64.vmoptions`；本机界面为中文（简体）
- Telegram 见 023：Arch 官方 `extra` 单包 `telegram-desktop`（Official Telegram Desktop client，当前 7.5.4-1；自带 `/usr/bin/Telegram`、`org.telegram.desktop.desktop` 与 `org.telegram.desktop` 图标，Qt6 原生 Wayland，DMS 托盘图标可用）；使用系统代理环境变量（`ALL_PROXY`/`HTTP(S)_PROXY=127.0.0.1:7890`，见 028）经 mihomo 代理连接 Telegram DC，无需应用内单独配置代理；数据目录 `~/.local/share/TelegramDesktop`；界面为简体中文，首次启动为欢迎/登录界面
- `AGENT.md` 为文档规则文件，其中包含与目标机器绑定的配置约定，请勿直接套用到其他环境
