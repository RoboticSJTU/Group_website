# Jetson AGX Thor：首次连接与远程桌面

本手册适用于 Ubuntu/Linux 电脑用网线直连实验室的 Thor。Thor 与 [4090 服务器](ROPL_4090_SERVER_MANUAL.md) 是两台独立机器，可用同一个 `turbovnc` 命令选择目标。

| 设备 | 地址 | SSH | 远程桌面 |
| --- | --- | --- | --- |
| Jetson AGX Thor | `192.168.10.42/24`，有线直连 | `ssh thor` | `turbovnc thor` |
| 4090 服务器 | `10.11.10.209`，校内网或学院 VPN | `ssh ropl-4090` | `turbovnc 4090` |

## 1. 配置电脑的直连网口

用 RJ45 网线连接电脑和 Thor；USB 转网口也可以。电脑可以继续通过 Wi‑Fi 或另一个网口联网。以下命令都在**电脑本机**运行，不改 Thor 的地址。

```bash
ip -br link
ip -4 route show
```

插拔网线，找出出现 `LOWER_UP` 的网口。示例网口 `enx842141f3bd09` 是一台电脑的 USB 网卡名，请按实际替换。如果 Wi‑Fi、VPN 或另一个网口已占用 `192.168.10.0/24`，先解决网段冲突再配置。以下示例也假设直连线上没有其他设备占用 `192.168.10.2`；若已占用，改用另一个空闲地址，例如 `192.168.10.3/24`。

使用 NetworkManager 的电脑，**首次**建立一个专用配置，不填写网关或 DNS：

```bash
IFACE=enx842141f3bd09
nmcli connection add type ethernet con-name thor-direct ifname "$IFACE" \
  connection.autoconnect no ipv4.method manual ipv4.addresses 192.168.10.2/24 \
  ipv4.never-default yes ipv6.method disabled
```

此配置会保存。插上 Thor 网线后手动启用，避免该网口换接其他网络时误用静态地址：

```bash
nmcli connection up thor-direct
ip route get 192.168.10.42
ping -c 3 192.168.10.42
```

预期路由使用直连网口，`src` 是电脑配置的地址。不用时运行 `nmcli connection down thor-direct`。若只想临时测试，也可改用 `sudo ip addr add 192.168.10.2/24 dev "$IFACE"`，不要和 NetworkManager 方案叠加。

## 2. 建立 SSH 登录

先确认能用管理员提供的 `nvidia` 账号登录。第一次连时向管理员核对 SSH **主机密钥指纹**，一致才接受；若提示主机密钥变更，不要直接删掉旧记录或跳过校验。

```bash
ssh nvidia@192.168.10.42
```

退出回本机。如果已有 SSH 公私钥，保留并复用；仅在没有可用密钥时运行 `ssh-keygen -t ed25519`。把公钥安装到 Thor，按提示输入 Thor 的登录密码：

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub nvidia@192.168.10.42
```

将以下配置合并到本机 `~/.ssh/config`，不要覆盖已有配置；换用其他密钥时修改 `IdentityFile`：

```sshconfig
Host thor
    HostName 192.168.10.42
    User nvidia
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    StrictHostKeyChecking yes

Host ropl-4090
    HostName 10.11.10.209
    User YOUR_4090_USERNAME
```

把 `YOUR_4090_USERNAME` 替换为管理员分配的 4090 账号；只用 Thor 可以不添加第二段。先运行 `ssh -o BatchMode=yes thor hostname` 验证公钥登录，以后直接 `ssh thor`。4090 首次连接同样应核对主机密钥，然后用 `ssh ropl-4090` 验证账户。

## 3. 用一个命令启动或连接桌面

在本机安装 TurboVNC Viewer（本机无需安装 VNC Server）。在本仓库根目录执行：

```bash
mkdir -p ~/.local/bin
install -m 755 scripts/turbovnc ~/.local/bin/turbovnc
turbovnc thor
```

如果终端找不到命令，重新登录终端，或运行 `export PATH="$HOME/.local/bin:$PATH"`。

- `turbovnc thor`：按需启动或复用 Thor 的 `:1` XFCE 桌面。使用 Thor 已配置的 VNC 密码文件，通常无需手输 VNC 密码；XFCE 面板提供应用菜单、任务栏和系统托盘，可打开终端、文件管理器或 CC Switch。
- `turbovnc 4090`：需在校内网或连学院 VPN。没有桌面时新建自己的桌面（首次可能要求设置 VNC 密码）；只有一个桌面时直接连接。Viewer 会提示输入该账户的 VNC 密码，它不是 SSH 登录密码。
- `turbovnc 4090 :2`：有多个已运行桌面时选择其中一个。先用 `ssh ropl-4090 vncserver -list` 查自己的桌面号。

两个快捷命令都通过 SSH 隧道连接；Thor 不对局域网开放 VNC 端口。关闭 Viewer 不会退出远程桌面。要显式停止 Thor 桌面，先保存工作，再运行 `ssh thor vncserver -kill :1`。

## 4. 不用快捷脚本时

Thor 已安装 TurboVNC Server。若要手动连接，先确认 `ssh thor vncserver -list` 有 `:1`；没有时运行 `ssh thor vncserver :1`。在本机另开终端建立隧道（这个终端要保持打开）：

```bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:15901:127.0.0.1:5901 thor
```

再打开 TurboVNC Viewer，连接 `127.0.0.1::15901`。双冒号表示后面是 TCP 端口。手动连接需要 Thor 的 VNC 密码；不知道密码时建议使用快捷脚本。若管理员需要重置 VNC 密码，在 Thor 上运行 `vncpasswd`。

## 5. 常见问题

| 现象 | 检查 |
| --- | --- |
| 网口只有 `fe80::…`，没有 IPv4 | 启用 `thor-direct`，用 `ip -br -4 addr` 确认。`192.168.55.1` 不是本手册使用的有线地址。 |
| `ping` 不通 | 检查网线、`LOWER_UP` 和 `ip route get 192.168.10.42`；不要把静态地址加到 Wi‑Fi 网口。 |
| SSH 报 `Permission denied` | 核对目标账号、公钥是否装到了该账号，以及 `~/.ssh/config` 的 `IdentityFile`。 |
| VNC 报本地端口已占用 | 先关闭旧隧道或 Viewer。脚本分别使用本机 `15901`（Thor）和 `15902`（4090）。 |

Thor 的 VNC 桌面是独立的 XFCE 会话，不等同于接显示器的 Ubuntu GNOME 桌面。要退回轻量 Openbox 桌面，可在 Thor 上备份当前配置后恢复保留的配置文件：

```bash
cp -p ~/.vnc/turbovncserver.conf ~/.vnc/turbovncserver.xfce.conf
cp -p ~/.vnc/turbovncserver.openbox.conf ~/.vnc/turbovncserver.conf
vncserver -kill :1
vncserver :1
```

不要假定 4090 手册里的 `vglrun` 配置也适用于 Thor。
