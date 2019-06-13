# Shadowsocks

>[Shadowsocks](https://github.com/shadowsocks/shadowsocks) 是一款应用软件，实现 [SOCKS5](https://en.wikipedia.org/wiki/SOCKS) 框架；可以方便而安全地穿透防火墙，实现客户端与服务端之间的 TCP 和 UDP 通信。

## 架设 Shadowsocks 服务端
架设 Shadowsocks 服务端，首先需要安装 python 运行环境。
```bash
sudo apt-get install python-pip
sudo pip install git+https://github.com/shadowsocks/shadowsocks.git@master
```
接下来编辑配置文件`/etc/shadowsocks.json`，如下：
```json
{
    "server": "0.0.0.0",
    "port_password": {
        "8381": "foobar1",
        "8382": "foobar2",
        "8383": "foobar3",
        "8384": "foobar4"
    },
    "timeout": 300,
    "method": "salsa20",
    "fast_open": false
}
```
然后在`~/.bashrc`添加别称：
```bash
alias ssserver='ssserver -c /etc/shadowsocks.json -d --user ssuser'
```
>记得使用 `useradd` 指令添加用户 `ssuser`

接下来你只要使用
```bash
ssserver start
```
或者
```bash
ssserver stop
```
就可以运行或停止 Shadowsocks 服务端了。

【注意】为了使用`salsa20`作为加密算法，你必须安装`libsodium`：
```bash
sudo apt-get install build-essential
wget https://github.com/jedisct1/libsodium/releases/download/1.0.13/libsodium-1.0.13.tar.gz
tar -xvf libsodium-1.0.13.tar.gz && cd libsodium-1.0.13 && ./configure && make -j2
sudo make install
sudo ldconfig
```
更多高级用法，访问[官方维基](https://github.com/shadowsocks/shadowsocks/wiki)。

## 参考文档
1. [SOCKS Protocol Version 5 (RFC 1928)](https://tools.ietf.org/html/rfc1928)
2. [SOCKS Method Value](http://www.iana.org/assignments/socks-methods/socks-methods.xhtml)
3. [Username/Password Authentication for SOCKS V5 (RFC 1929)](https://tools.ietf.org/html/rfc1929)
4. [GSS-API Authentication Method for SOCKS Version 5 (RFC 1961)](https://tools.ietf.org/html/rfc1961)
5. [Challenge-Handshake Authentication Protocol for SOCKS V5](https://tools.ietf.org/html/draft-ietf-aft-socks-chap-01)


# shadowsocks-libev
_shadowsocks-libev_ 版本的特点是内存占用小（600k左右），低 CPU 消耗。

## 安装
```bash
# Debian 9
sudo sh -c 'printf "deb http://deb.debian.org/debian stretch-backports main" > /etc/apt/sources.list.d/stretch-backports.list'
sudo apt update
sudo apt -t stretch-backports install shadowsocks-libev
```

## 测试运行
```bash
ss-server -c /etc/shadowsocks-libev/config.json -u
```

## 后台运行
```bash
# 开启
sudo service shadowsocks-libev start
# 查看状态
systemctl status shadowsocks-libev
```

## 重要文件
<table>
<tr><th>配置文件</th><td><code>/etc/shadowsocks-libev/config.json</code></td></tr>
<tr><th>日志文件</th><td><code>/var/log/syslog</code></td></tr>
</table>

## 透明代理
即在路由器运行 shadowsocks-libev，对经过路由的所有流量进行鉴别
```bash
# Create new chain
iptables -t nat -N SHADOWSOCKS
iptables -t mangle -N SHADOWSOCKS

# Ignore your shadowsocks server's addresses
# It's very IMPORTANT, just be careful.
iptables -t nat -A SHADOWSOCKS -d 123.123.123.123 -j RETURN

# Ignore LANs and any other addresses you'd like to bypass the proxy
# See Wikipedia and RFC5735 for full list of reserved networks.
# See ashi009/bestroutetb for a highly optimized CHN route list.
iptables -t nat -A SHADOWSOCKS -d 0.0.0.0/8 -j RETURN
iptables -t nat -A SHADOWSOCKS -d 10.0.0.0/8 -j RETURN
iptables -t nat -A SHADOWSOCKS -d 127.0.0.0/8 -j RETURN
iptables -t nat -A SHADOWSOCKS -d 169.254.0.0/16 -j RETURN
iptables -t nat -A SHADOWSOCKS -d 172.16.0.0/12 -j RETURN
iptables -t nat -A SHADOWSOCKS -d 192.168.0.0/16 -j RETURN
iptables -t nat -A SHADOWSOCKS -d 224.0.0.0/4 -j RETURN
iptables -t nat -A SHADOWSOCKS -d 240.0.0.0/4 -j RETURN

# Anything else should be redirected to shadowsocks's local port
iptables -t nat -A SHADOWSOCKS -p tcp -j REDIRECT --to-ports 12345

# Add any UDP rules
ip route add local default dev lo table 100
ip rule add fwmark 1 lookup 100
iptables -t mangle -A SHADOWSOCKS -p udp --dport 53 -j TPROXY --on-port 12345 --tproxy-mark 0x01/0x01

# Apply the rules
iptables -t nat -A PREROUTING -p tcp -j SHADOWSOCKS
iptables -t mangle -A PREROUTING -j SHADOWSOCKS

# Start the shadowsocks-redir
ss-redir -u -c /etc/config/shadowsocks.json -f /var/run/shadowsocks.pid
```

## 参考文档
1. [ss-local 终端代理（gfwlist） | Otokaze's Blog](https://www.zfl9.com/ss-local.html)
1. [Proxifier+Shadowshocks系统全局代理的正确姿势](http://blackwolfsec.cc/2016/09/19/Proxifier_Shadowshocks/)

# v2ray

本节以 Windows 平台为客户端平台，以 Linux 平台为服务端平台。

## 下载

在 Windows 平台上，从 Github 下载：

https://github.com/v2ray/v2ray-core/releases

在 Linux 平台上，利用脚本下载：

```bash
# 下载安装脚本
wget https://install.direct/go.sh
# 初次运行，安装 v2ray
sudo bash go.sh

# 启动 v2ray
sudo systemctl start v2ray
# 停止 v2ray
sudo systemctl stop v2ray
# 重启 v2ray
sudo systemctl restart v2ray

# 再次运行，更新 v2ray
sudo bash go.sh
```

## 配置

Linux 配置文件路径：
`/etc/v2ray/config.json`
`/usr/bin/v2ray/geosite.dat`

检测配置文件是否正确：
```bash
/usr/bin/v2ray/v2ray -test -config /etc/v2ray/config.json
```

## 参考文档
1. [V2Ray 配置指南](https://toutyrater.github.io/)

# 关于防火墙

切记使用 iptables 或 ufw 为 Shadowsocks 或 v2ray 提供可用的端口。

# 预防暴力破解密码

预防暴力破解 Shadowsocks 服务密码：
```bash
tail -F /var/log/shadowsocks.log | python autoban.py >log 2>log &
```
安装 denyhosts 预防暴力破解 ssh 密码：
```bash
sudo apt-get install denyhosts
```

## 参考文档
1. [Securing Public Shadowsocks](https://github.com/shadowsocks/shadowsocks/wiki/Securing-Public-Shadowsocks-Server)