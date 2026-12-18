# Docker 容器环境

## 1. 安装 Docker 与 Compose 插件

```bash
# Docker Engine（自动拉取 containerd/runc/nftables 等依赖）与 Compose、Buildx CLI 插件；版本由 Arch 仓库提供
sudo pacman -S --needed docker docker-compose docker-buildx
```

## 2. 配置 Docker 守护进程

```bash
# 数据目录使用数据盘 /data/docker；json-file 日志单文件 50MB、保留 3 份；
# 容器 DNS 使用国内解析，查询经宿主 TUN 由 mihomo 劫持为 fake-ip（容器访问境外走代理、国内直连）；
# 守护进程拉取/推送镜像经 mihomo 混合端口 127.0.0.1:7890（需系统代理开启），本地与局域网直连；
# 容器出站流量经 Docker 网桥进入宿主 TUN，由 mihomo 规则分流，无需在容器内额外设置代理环境变量；
# /etc/docker/daemon.json 为 JSON 格式，无注释
sudo mkdir -p /etc/docker
[ -f /etc/docker/daemon.json ] && sudo cp -n /etc/docker/daemon.json /etc/docker/daemon.json.bak
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "data-root": "/data/docker",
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

## 3. 配置数据盘挂载依赖

```bash
# 数据目录位于 /data（数据盘，按 007 文档挂载）；确保数据盘挂载完成后再启动 docker.service
sudo mkdir -p /etc/systemd/system/docker.service.d
[ -f /etc/systemd/system/docker.service.d/10-data-root.conf ] && sudo cp -n /etc/systemd/system/docker.service.d/10-data-root.conf /etc/systemd/system/docker.service.d/10-data-root.conf.bak
sudo tee /etc/systemd/system/docker.service.d/10-data-root.conf >/dev/null <<'EOF'
##############################
# Docker：数据目录位于 /data，确保数据盘挂载后再启动 docker.service
##############################
[Unit]
RequiresMountsFor=/data
EOF
```

## 4. 配置当前用户 docker 组

```bash
# docker 组等价于 root 权限；仅加入当前用户，重新登录后生效
sudo usermod -aG docker orin
```

## 5. 启动 Docker 服务

```bash
# 系统代理为用户级服务（登录后运行），镜像拉取与容器联网依赖 mihomo 代理/TUN
sudo systemctl daemon-reload
sudo systemctl enable --now docker.service
sudo systemctl restart docker.service
```
