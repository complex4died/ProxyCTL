# ProxyCTL

中文 | [English](README_en.md)

基于 **sing-box TUN + systemd** 的 Linux 临时透明代理管理工具。

ProxyCTL 用于复用局域网内已有的 SOCKS5 代理服务，使 Linux 服务器能够按需访问 Docker Hub、GitHub、Conda、PyPI 等外部服务。默认开启 5 分钟，到期自动关闭，无需为服务器单独维护代理订阅。

这是一个面向个人使用的轻量级 Shell 工具，不包含代理内核，也不负责提供上游代理服务。

## 功能

- 一键开启、关闭和查询代理状态。
- 默认开启 5 分钟，支持自定义 1–1440 分钟。
- 使用 systemd timer 自动关闭代理，不依赖当前 SSH 会话。
- 使用 sing-box TUN 接管符合路由规则的系统网络流量。
- 保留配置中指定的局域网地址直连。
- 启动前检查配置，启动后检查服务状态。
- 上游代理地址与控制脚本分离，便于更换代理宿主机。

## 工作原理

```text
Linux Server
    ├── proxyctl → systemd service / timer
    └── sing-box TUN
         ├── LAN → Direct
         └── SOCKS5 → LAN Proxy Host → Internet
```

上游代理可以是 macOS 上的 Shadowrocket，也可以是其他提供局域网 SOCKS5 服务的软件。使用 HTTP 代理时，需要相应修改 sing-box 出站配置，并注意协议支持范围。

## 项目结构

```text
.
├── bin/
│   └── proxyctl                   # Bash 控制脚本
├── config/
│   └── proxy-temp.json.example    # sing-box 配置模板
├── systemd/
│   ├── proxy-temp-off.service     # 自动关闭服务
│   └── proxy-temp.service         # sing-box 服务
└── README.md
```

自动关闭定时器由脚本动态生成于 `/run/systemd/system/proxy-temp-off.timer`，无需手动安装。

## 环境要求

- Linux，原始使用环境为 Ubuntu 24.04。
- Bash、systemd、sudo（非 root 用户执行时）。
- sing-box 1.10 或更高版本。模板中的 `auto_redirect` 依赖 nftables，低版本会直接启动失败。
- 可访问的局域网 SOCKS5 上游代理。
- 具有修改系统网络配置和管理 systemd 服务的权限。

sing-box 安装参考：[官方安装文档](https://sing-box.sagernet.org/installation/package-manager/)。

## 安装与配置

### 1. 获取项目文件

```bash
git clone https://github.com/complex4died/ProxyCTL.git
cd ProxyCTL
```

无法使用 git 时，可在仓库页面选择 **Code → Download ZIP**，解压后进入该目录。

以下命令均在项目根目录执行。首次部署建议保留服务器控制台或其他可用的管理入口。

### 2. 安装 sing-box

Ubuntu / Debian 使用官方 APT 源：

```bash
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSL https://sing-box.app/gpg.key -o /etc/apt/keyrings/sagernet.asc
sudo chmod a+r /etc/apt/keyrings/sagernet.asc
echo 'Types: deb
URIs: https://deb.sagernet.org/
Suites: *
Components: *
Enabled: yes
Signed-By: /etc/apt/keyrings/sagernet.asc' | sudo tee /etc/apt/sources.list.d/sagernet.sources
sudo apt-get update
sudo apt-get install sing-box
```

RHEL / Fedora（DNF 5）使用官方源：

```bash
sudo dnf config-manager addrepo --from-repofile=https://sing-box.app/sing-box.repo
sudo dnf install sing-box
```

DNF 4 需先安装 `dnf-plugins-core`，并把第一条命令改为 `sudo dnf config-manager --add-repo https://sing-box.app/sing-box.repo`。

其他发行版可直接用官方脚本安装最新版：

```bash
curl -fsSL https://sing-box.app/install.sh | sh
```

安装完成后确认版本，需为 1.10 或更高：

```bash
command -v sing-box
sing-box version
```

包管理器安装会附带一个 `sing-box.service`，本工具不使用它。若该服务正在运行，会和 `proxy-temp.service` 争抢 TUN 设备与 53 端口，请先停止：

```bash
sudo systemctl disable --now sing-box
```

### 3. 确认上游代理

在代理宿主机上启用局域网共享，并确保防火墙允许可信设备连接代理端口。

下面使用示例 IP `192.168.1.100` 和端口 `7890`，请替换为实际值：

```bash
nc -vz 192.168.1.100 7890
curl -Iv --max-time 15 \
  -x socks5h://192.168.1.100:7890 \
  https://registry-1.docker.io/v2/
```

Docker Registry 返回 `401 Unauthorized` 通常表示网络请求已到达服务端，但尚未认证。

### 4. 安装项目文件

如果目标路径已存在配置或脚本，请先备份，以下命令会覆盖同名文件。

```bash
sudo install -d /etc/sing-box
sudo install -m 600 config/proxy-temp.json.example /etc/sing-box/proxy-temp.json
sudo install -m 755 bin/proxyctl /usr/local/bin/proxyctl
sudo install -m 644 systemd/proxy-temp.service /etc/systemd/system/
sudo install -m 644 systemd/proxy-temp-off.service /etc/systemd/system/
```

### 5. 修改 sing-box 配置

```bash
sudo nano /etc/sing-box/proxy-temp.json
```

根据实际网络环境调整：

| 配置项 | 说明 |
| --- | --- |
| `outbounds` 中的 `server` | 上游代理 IP |
| `server_port` | 上游代理端口 |
| `version` | SOCKS 协议版本，默认 `5` |
| `route_exclude_address` | 需要保持直连的网段，包括上游代理和 SSH 管理网络 |
| `route.rules` | 与实际直连网段对应的路由规则 |
| TUN `address` | 不与 Docker、VPN、物理网卡等现有网络重叠的地址；默认 `198.18.0.1/30` 属于基准测试保留段，可避开 Docker 默认占用的 172.17–172.31 |

确认上游代理及管理网段存在可用的物理网络路由，不要直接照搬示例网段。

`route_exclude_address` 与 `route.rules` 中的 `ip_cidr` 需要保持一致：前者决定哪些流量不进入 TUN，后者保证已进入 TUN 的匹配流量仍然直连。只改一处会让部分流量悄悄走代理。

### 6. 验证并加载服务

```bash
command -v sing-box
sing-box version
sudo sing-box check -c /etc/sing-box/proxy-temp.json
sudo systemctl daemon-reload
```

如果 sing-box 不在 `/usr/bin/sing-box`，请先修改 `/etc/systemd/system/proxy-temp.service` 中的 `ExecStart`，再执行 `daemon-reload`。

代理服务默认不设置开机自启动，无需执行 `systemctl enable`。

## 使用方法

| 命令 | 说明 |
| --- | --- |
| `proxyctl on` | 开启代理，默认 5 分钟 |
| `proxyctl on 30` | 开启代理 30 分钟 |
| `proxyctl status` | 查看服务与定时器状态 |
| `proxyctl off` | 手动关闭代理 |

时间单位为分钟，取值范围为 1–1440。

再次执行 `proxyctl on` 会停止并重新启动代理服务，同时重设定时器，可能中断现有网络连接。

`on` 执行前会校验当前 SSH 客户端地址（`SSH_CLIENT`）是否被配置中的直连网段覆盖。未覆盖时直接拒绝启动并提示需要补充的网段，避免把当前管理会话切断。

### 使用示例

```bash
# 临时拉取 Docker 镜像
proxyctl on 30
docker pull ubuntu:24.04
proxyctl off

# 临时访问 GitHub
proxyctl on 10
git clone https://github.com/oushujun/LTR_FINDER_parallel.git
proxyctl off

# 安装 Python 包
proxyctl on 10
pip install biopython
proxyctl off
```

如果任务耗时超过设定时间，代理仍会自动关闭，不会等待任务完成。

### 验证透明代理

```bash
# 1. 基础网络：局域网 ICMP 与国内站点应正常
ping -c 3 192.168.1.100
curl --noproxy '*' -m 15 -sS -o /dev/null -w 'baidu %{http_code}\n' https://www.baidu.com

# 2. 开启代理
proxyctl on 5

# 3. 国外站点此时应可访问，Docker Registry 返回 401 属正常
curl --noproxy '*' -m 15 -sS -o /dev/null -w 'google %{http_code}\n' https://www.google.com
curl --noproxy '*' -I --max-time 15 https://registry-1.docker.io/v2/

# 4. 查看状态并关闭
proxyctl status
ip addr show proxy-tun
proxyctl off
```

判断标准：开启代理前 `www.baidu.com` 正常、`www.google.com` 超时；开启后两者都应返回状态码。只测一个站点无法区分"代理生效"和"网络本来就不通"。

`--noproxy '*'` 用于绕过 curl 自身的显式代理配置。服务处于 `active` 状态并不代表上游网络一定可用，仍需实际测试网络请求。

不要用 `ping www.google.com` 判断代理是否生效：SOCKS5 只承载 TCP/UDP，不转发 ICMP，开启代理后该命令必然超时。

## 更换代理宿主机

先确认新宿主机的端口和 SOCKS5 服务可用，再修改 `/etc/sing-box/proxy-temp.json` 中的 `server` 和 `server_port`。如果跨网段，还需检查直连规则、SSH 管理网段及物理网络路由。

```bash
sudo sing-box check -c /etc/sing-box/proxy-temp.json
proxyctl off
proxyctl on 5
```

仅修改 JSON 配置时无需执行 `systemctl daemon-reload`。

## 故障排查

```bash
# 检查配置
sudo sing-box check -c /etc/sing-box/proxy-temp.json

# 查看服务日志
sudo journalctl -u proxy-temp.service -n 50 --no-pager

# 查看定时器、路由和虚拟网卡
systemctl list-timers proxy-temp-off.timer --all
ip route
ip rule show
ip addr show proxy-tun

# 检查 Docker 是否有独立的代理配置
docker info | grep -i proxy
```

如果需要紧急停止代理，可执行：

```bash
sudo systemctl stop proxy-temp.service
sudo systemctl stop proxy-temp-off.timer
```

停止后可检查服务状态与 TUN 接口。不要在不了解规则来源的情况下清空系统路由或防火墙。

## 注意事项与限制

- 这是系统级透明代理，可能影响同一台服务器上的其他用户和任务，仅在获得授权的网络环境中使用。
- TUN 不代表所有协议都可经 SOCKS5 转发，ICMP、部分 UDP 和 IPv6 流量存在限制；当前示例主要面向 IPv4。
- 不要将上游代理端口直接开放到公网，建议限制可信局域网设备访问。
- Docker daemon 等程序的独立代理配置不会被 ProxyCTL 自动修改或清理。
- 当前脚本未实现并发操作锁；避免多个终端同时执行开启或关闭命令。
- 当前 `off` 命令会忽略部分停止错误，必要时使用 `systemctl is-active proxy-temp.service` 确认服务确实停止。
- 定时器属于运行时配置，重启后消失；异常退出后的网络恢复仍需根据实际环境检查。
- 上传 GitHub 前请检查配置模板是否包含真实内网地址、认证凭据等不宜公开的信息。

## 参考资料

- [sing-box](https://sing-box.sagernet.org/)
- [sing-box TUN](https://sing-box.sagernet.org/configuration/inbound/tun/)
- [sing-box Routing](https://sing-box.sagernet.org/configuration/route/)
- [systemd](https://www.freedesktop.org/software/systemd/man/)

## 贡献者

- [complex4died](https://github.com/complex4died) — 设计、实现与文档
- OpenAI Codex — 初始实现
- TraeCode AI 助手（DeepSeek-V4.1-Flash）— 代码审核、配置脱敏与开源发布
