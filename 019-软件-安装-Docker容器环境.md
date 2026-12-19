# Docker 容器环境

## 1. 安装 Docker 与 Compose 插件

```bash
# Docker Engine（自动拉取 containerd/runc/nftables 等依赖）与 Compose、Buildx CLI 插件；版本由 Arch 仓库提供
sudo pacman -S --needed docker docker-compose docker-buildx
```

## 2. 配置 Docker 守护进程

```bash
# 数据默认存放在系统盘（Docker Root Dir 为 /var/lib/docker，镜像内容由 containerd 存在 /var/lib/containerd；根分区剩余约 466GB，足够使用），不使用数据盘 /data；
# json-file 日志单文件 50MB、保留 3 份；
# 容器 DNS 使用国内解析，查询经宿主 TUN 由 mihomo 劫持为 fake-ip（容器访问境外走代理、国内直连）；
# 守护进程拉取/推送镜像经 mihomo 混合端口 127.0.0.1:7890（需系统代理开启），本地与局域网直连；
# 容器出站流量经 Docker 网桥进入宿主 TUN，由 mihomo 规则分流，无需在容器内额外设置代理环境变量；
# /etc/docker/daemon.json 为 JSON 格式，无注释
sudo mkdir -p /etc/docker
[ -f /etc/docker/daemon.json ] && sudo cp -n /etc/docker/daemon.json /etc/docker/daemon.json.bak
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "3"
  },
  "dns": ["223.5.5.5", "119.29.29.29"],
  "proxies": {
    "http-proxy": "http://127.0.0.1:7890",
    "https-proxy": "http://127.0.0.1:7890",
    "no-proxy": "localhost,127.0.0.1,::1,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,.local,.lan"
  }
}
EOF
```

## 3. 配置网络在线等待

```bash
# Docker 依赖 network-online.target；eno1 未接线时 systemd-networkd-wait-online 默认等待全部网卡并超时 120 秒，
# 会阻塞 docker.service 启动并留下 failed 单元；将 eno1 设为不要求在线（仅 wlan0 参与等待）
[ -f /etc/systemd/network/20-ethernet.network ] && sudo cp -n /etc/systemd/network/20-ethernet.network /etc/systemd/network/20-ethernet.network.bak
sudo mkdir -p /etc/systemd/network/20-ethernet.network.d
[ -f /etc/systemd/network/20-ethernet.network.d/10-not-required-online.conf ] && sudo cp -n /etc/systemd/network/20-ethernet.network.d/10-not-required-online.conf /etc/systemd/network/20-ethernet.network.d/10-not-required-online.conf.bak
sudo tee /etc/systemd/network/20-ethernet.network.d/10-not-required-online.conf >/dev/null <<'EOF'
##############################
# 网络：eno1 未接线时不参与 network-online 等待，避免 systemd-networkd-wait-online 超时阻塞 docker 等依赖 network-online.target 的服务
##############################
[Link]
RequiredForOnline=no
EOF
# networkctl 重载会清空 mihomo 的 TUN 路由规则，需重启 mihomo 恢复（见 026 第 3 节）
sudo networkctl reload
systemctl --user restart mihomo.service
sudo systemctl restart systemd-networkd-wait-online.service
```

## 4. 配置 docker 仅 root 控制

```bash
# Docker 保持仅 root 控制：当前用户不加入 docker 组，也不修改 docker.socket 属组；docker / docker compose 统一通过 sudo 执行
# 若曾加入 docker 组或自定义过 socket 属组，先恢复默认（仅 root 可访问 socket）
sudo gpasswd -d orin docker 2>/dev/null || true
sudo rm -f /etc/systemd/system/docker.socket.d/10-socket-group.conf
sudo rmdir /etc/systemd/system/docker.socket.d 2>/dev/null || true
sudo systemctl daemon-reload
sudo systemctl restart docker.socket docker.service
```

## 5. 启动 Docker 服务

```bash
# 当前用户不加入 docker 组：docker / docker compose / docker buildx 命令统一通过 sudo 执行；
# 系统代理为用户级服务（登录后运行），镜像拉取与容器联网依赖 mihomo 代理/TUN
sudo systemctl enable --now docker.service
sudo systemctl restart docker.service
```
