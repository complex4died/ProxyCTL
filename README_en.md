# ProxyCTL

[中文文档](README.md) | English

A lightweight, temporary transparent proxy manager for Linux, powered by **sing-box TUN and systemd**.

ProxyCTL reuses an existing SOCKS5 proxy on the local network, allowing Linux servers to access external services such as Docker Hub, GitHub, Conda, and PyPI on demand. The proxy runs for five minutes by default and shuts down automatically, eliminating the need to maintain a separate proxy subscription on the server.

Designed for personal use, ProxyCTL is a lightweight shell utility rather than a standalone proxy engine or an upstream proxy provider.

## Features

- Simple commands to enable, disable, and check proxy status.
- Default duration of five minutes, configurable from 1 to 1440 minutes.
- Automatic shutdown via a systemd timer, independent of the current SSH session.
- Transparent interception of system network traffic matching the sing-box TUN routing rules.
- Direct access to explicitly configured local network addresses.
- Configuration validation before startup and service status checks after startup.
- Upstream proxy settings separated from the control script for easy host migration.

## How It Works

```text
Linux Server
    ├── proxyctl → systemd service / timer
    └── sing-box TUN
         ├── LAN → Direct
         └── SOCKS5 → LAN Proxy Host → Internet
```

The upstream proxy can be Shadowrocket on macOS or any other software providing an accessible SOCKS5 proxy on the local network. To use an HTTP proxy instead, modify the sing-box outbound configuration and account for its protocol limitations.

## Project Structure

```text
.
├── bin/
│   └── proxyctl                   # Bash control script
├── config/
│   └── proxy-temp.json.example    # sing-box configuration template
├── systemd/
│   ├── proxy-temp-off.service     # Automatic shutdown service
│   └── proxy-temp.service         # sing-box service
├── README.md
└── README_en.md
```

The shutdown timer is dynamically generated at `/run/systemd/system/proxy-temp-off.timer` and does not require manual installation.

## Requirements

- Linux (originally used on Ubuntu 24.04).
- Bash, systemd, and sudo when running as a non-root user.
- sing-box 1.10 or newer. The `auto_redirect` option in the template depends on nftables, and older versions fail to start.
- An accessible SOCKS5 upstream proxy on the local network.
- Permissions to modify system network settings and manage systemd services.

For sing-box installation, refer to the [official installation guide](https://sing-box.sagernet.org/installation/package-manager/).

## Installation and Configuration

### 1. Get the Project Files

```bash
git clone https://github.com/complex4died/ProxyCTL.git
cd ProxyCTL
```

If git is unavailable, use **Code → Download ZIP** on the repository page and enter the extracted directory.

Run the following commands from the project root directory. For the initial deployment, keep access to a server console or another working management channel.

### 2. Install sing-box

Ubuntu / Debian via the official APT repository:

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

RHEL / Fedora (DNF 5) via the official repository:

```bash
sudo dnf config-manager addrepo --from-repofile=https://sing-box.app/sing-box.repo
sudo dnf install sing-box
```

DNF 4 requires `dnf-plugins-core` first, and the first command becomes `sudo dnf config-manager --add-repo https://sing-box.app/sing-box.repo`.

Other distributions can use the official script to install the latest release:

```bash
curl -fsSL https://sing-box.app/install.sh | sh
```

Confirm the version after installation; 1.10 or newer is required:

```bash
command -v sing-box
sing-box version
```

The package also ships a `sing-box.service` that this tool does not use. If it is running, it competes with `proxy-temp.service` for the TUN device and port 53, so stop it first:

```bash
sudo systemctl disable --now sing-box
```

### 3. Verify the Upstream Proxy

Enable LAN sharing on the proxy host and ensure its firewall allows trusted devices to connect to the proxy port.

The following examples use `192.168.1.100` and port `7890`. Replace them with your actual settings:

```bash
nc -vz 192.168.1.100 7890
curl -Iv --max-time 15 \
  -x socks5h://192.168.1.100:7890 \
  https://registry-1.docker.io/v2/
```

A `401 Unauthorized` response from Docker Registry generally indicates that the request reached the server but has not been authenticated.

### 4. Install Project Files

Back up any existing configuration files or scripts at the destination paths first. The following commands overwrite files with matching names.

```bash
sudo install -d /etc/sing-box
sudo install -m 600 config/proxy-temp.json.example /etc/sing-box/proxy-temp.json
sudo install -m 755 bin/proxyctl /usr/local/bin/proxyctl
sudo install -m 644 systemd/proxy-temp.service /etc/systemd/system/
sudo install -m 644 systemd/proxy-temp-off.service /etc/systemd/system/
```

### 5. Configure sing-box

```bash
sudo nano /etc/sing-box/proxy-temp.json
```

Adjust the following settings to match your network environment:

| Setting | Description |
| --- | --- |
| `server` in `outbounds` | Upstream proxy IP address |
| `server_port` | Upstream proxy port |
| `version` | SOCKS protocol version, defaults to `5` |
| `route_exclude_address` | Networks that must remain directly accessible, including the upstream proxy and SSH management network |
| `route.rules` | Routing rules corresponding to the actual direct-access networks |
| TUN `address` | An address that does not overlap with Docker, VPN, physical interfaces, or other existing networks; the default `198.18.0.1/30` comes from the benchmarking range and avoids Docker's default 172.17–172.31 pool |

Verify that usable physical network routes exist for the upstream proxy and management networks. Do not blindly copy the example subnets.

Keep the `ip_cidr` entries in `route_exclude_address` and `route.rules` in sync: the former decides which traffic never enters the TUN, the latter keeps matching traffic direct once it does. Updating only one of them silently routes part of the traffic through the proxy.

### 6. Validate Configuration and Load Services

```bash
command -v sing-box
sing-box version
sudo sing-box check -c /etc/sing-box/proxy-temp.json
sudo systemctl daemon-reload
```

If sing-box is not installed at `/usr/bin/sing-box`, update `ExecStart` in `/etc/systemd/system/proxy-temp.service` before running `daemon-reload`.

The proxy service is not configured to start automatically at boot. There is no need to run `systemctl enable`.

## Usage

| Command | Description |
| --- | --- |
| `proxyctl on` | Enable the proxy for five minutes |
| `proxyctl on 30` | Enable the proxy for 30 minutes |
| `proxyctl status` | Display service and timer status |
| `proxyctl off` | Manually disable the proxy |

Duration is specified in minutes, with an allowed range of 1–1440.

Running `proxyctl on` again stops and restarts the proxy service and resets the timer. This may interrupt existing network connections.

Before starting, `on` checks whether the current SSH client address (`SSH_CLIENT`) is covered by a direct-route range in the configuration. If it is not, the command refuses to start and reports the missing range, so the administrative session is not cut off.

### Examples

```bash
# Temporarily pull a Docker image
proxyctl on 30
docker pull ubuntu:24.04
proxyctl off

# Temporarily access GitHub
proxyctl on 10
git clone https://github.com/oushujun/LTR_FINDER_parallel.git
proxyctl off

# Install a Python package
proxyctl on 10
pip install biopython
proxyctl off
```

If a task exceeds the configured duration, the proxy still shuts down automatically without waiting for the task to finish.

### Verify Transparent Proxying

```bash
# 1. Baseline: LAN ICMP and a domestic site should work
ping -c 3 192.168.1.100
curl --noproxy '*' -m 15 -sS -o /dev/null -w 'baidu %{http_code}\n' https://www.baidu.com

# 2. Enable the proxy
proxyctl on 5

# 3. Foreign sites should now respond; a 401 from Docker Registry is expected
curl --noproxy '*' -m 15 -sS -o /dev/null -w 'google %{http_code}\n' https://www.google.com
curl --noproxy '*' -I --max-time 15 https://registry-1.docker.io/v2/

# 4. Inspect status and shut down
proxyctl status
ip addr show proxy-tun
proxyctl off
```

Expected result: before enabling, `www.baidu.com` responds while `www.google.com` times out; after enabling, both return an HTTP status code. Testing a single site cannot distinguish "the proxy works" from "the network was already broken".

The `--noproxy '*'` option bypasses curl's explicit proxy configuration. An `active` service status does not guarantee upstream connectivity; an actual network request is still required.

Do not use `ping www.google.com` to judge whether the proxy works: SOCKS5 carries only TCP and UDP, so ICMP is not forwarded and the command always times out while the proxy is enabled.

## Changing the Upstream Proxy Host

First verify that the new host's port and SOCKS5 service are accessible. Then update `server` and `server_port` in `/etc/sing-box/proxy-temp.json`. If the new host is on a different subnet, also check the direct-routing rules, SSH management network, and physical network routes.

```bash
sudo sing-box check -c /etc/sing-box/proxy-temp.json
proxyctl off
proxyctl on 5
```

Running `systemctl daemon-reload` is unnecessary when only the JSON configuration has changed.

## Troubleshooting

```bash
# Validate the configuration
sudo sing-box check -c /etc/sing-box/proxy-temp.json

# Inspect service logs
sudo journalctl -u proxy-temp.service -n 50 --no-pager

# Inspect the timer, routing rules, and TUN interface
systemctl list-timers proxy-temp-off.timer --all
ip route
ip rule show
ip addr show proxy-tun

# Check for independent Docker proxy settings
docker info | grep -i proxy
```

To stop the proxy in an emergency, run:

```bash
sudo systemctl stop proxy-temp.service
sudo systemctl stop proxy-temp-off.timer
```

After stopping the proxy, inspect the service status and TUN interface. Do not flush system routing or firewall rules without understanding their origin.

## Security Notes and Limitations

- This is a system-level transparent proxy and may affect other users and tasks on the same server. Use it only in authorized network environments.
- TUN does not guarantee that all protocols can be forwarded through SOCKS5. ICMP, some UDP traffic, and IPv6 traffic have limitations; the current example primarily targets IPv4.
- Do not expose the upstream proxy port directly to the public Internet. Restrict access to trusted LAN devices.
- ProxyCTL does not automatically modify or remove independent proxy settings used by applications such as the Docker daemon.
- The current script does not implement concurrency locking. Avoid running enable or disable commands simultaneously from multiple terminals.
- The current `off` command ignores some shutdown errors. If necessary, use `systemctl is-active proxy-temp.service` to verify that the service has actually stopped.
- The timer is a runtime configuration and disappears after reboot. Network recovery after abnormal termination still needs to be checked according to the actual environment.
- Before publishing to GitHub, check the configuration template for actual internal IP addresses, authentication credentials, or other information that should not be publicly disclosed.

## References

- [sing-box](https://sing-box.sagernet.org/)
- [sing-box TUN](https://sing-box.sagernet.org/configuration/inbound/tun/)
- [sing-box Routing](https://sing-box.sagernet.org/configuration/route/)
- [systemd](https://www.freedesktop.org/software/systemd/man/)

## Contributors

- [complex4died](https://github.com/complex4died) — design, implementation, and documentation
- OpenAI Codex — initial implementation
- TraeCode AI assistant (DeepSeek-V4.1-Flash) — code review, configuration sanitization, and open-source release
