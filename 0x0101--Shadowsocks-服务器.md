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

## `ss-server`

### 测试运行
```bash
ss-server -c /etc/shadowsocks-libev/config.json -u
```

### 后台运行
```bash
# 开启
sudo service shadowsocks-libev start
# 查看状态
systemctl status shadowsocks-libev
```

### 重要文件
<table>
<tr><th>配置文件</th><td><code>/etc/shadowsocks-libev/config.json</code></td></tr>
<tr><th>日志文件</th><td><code>/var/log/syslog</code></td></tr>
</table>

## `ss-redir`

### 透明代理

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

## `ss-local`

### 重要文件
<table>
<tr><th>配置文件</th><td><code>/etc/shadowsocks-libev/config.json</code></td></tr>
<tr><th>环境文件</th><td><code>/etc/default/shadowsocks-libev</code></td></tr>
<tr><th>运行文件</th><td><ul>
<li><code>/etc/init.d/shadowsocks-libev</code></li>
<li><code>/etc/systemd/system/multi-user.target.wants/shadowsocks-libev.service</code></li>
</ul></td></tr>
<tr><th>日志文件</th><td><code>/var/log/syslog</code></td></tr>
</table>

### 详细配置

> /etc/shadowsocks-libev/config.json
```json
{
        "server":"1.2.3.4",
        "server_port":1234,
        "method":"aes-128-cfb",
        "password":"123456",
        "local_address":"127.0.0.1",
        "local_port":1080,
        "fast_open":true,
        "workers":1,
        "reuse_port":true,
        "no_delay":true,
        "nameserver":"8.8.8.8",
        "mode":"tcp_and_udp"
}
```

> /etc/default/shadowsocks-libev
```
# Defaults for shadowsocks initscript
# sourced by /etc/init.d/shadowsocks-libev
# installed at /etc/default/shadowsocks-libev by the maintainer scripts

#
# This is a POSIX shell fragment
#
# Note: `START', `GROUP' and `MAXFD' options are not recognized by systemd.
# Please change those settings in the corresponding systemd unit file.

# Enable during startup?
START=yes

# Configuration file
CONFFILE="/etc/shadowsocks-libev/config.json"

# Extra command line arguments
DAEMON_ARGS="-u"

# User and group to run the server as
USER=nobody
GROUP=nogroup

# Number of maximum file descriptors
MAXFD=32768
```

> /etc/init.d/shadowsocks-libev
```
#!/bin/sh
### BEGIN INIT INFO
# Provides:          shadowsocks-libev
# Required-Start:    $network $local_fs $remote_fs
# Required-Stop:     $remote_fs
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: lightweight secured socks5 proxy
# Description:       Shadowsocks-libev is a lightweight secured
#                    socks5 proxy for embedded devices and low end boxes.
### END INIT INFO

# Author: Max Lv <max.c.lv@gmail.com>

# PATH should only include /usr/ if it runs after the mountnfs.sh script
PATH=/sbin:/usr/sbin:/bin:/usr/bin
DESC=shadowsocks-libev       # Introduce a short description here
NAME=shadowsocks-libev       # Introduce the short client's name here
DAEMON=/usr/bin/ss-local     # Introduce the client's location here
DAEMON_ARGS=""               # Arguments to run the daemon with
PIDFILE=/var/run/$NAME/$NAME.pid
SCRIPTNAME=/etc/init.d/$NAME

# Exit if the package is not installed
[ -x $DAEMON ] || exit 0

# Read configuration variable file if it is present
[ -r /etc/default/$NAME ] && . /etc/default/$NAME

[ "$START" = "yes" ] || exit 0

: ${USER:="nobody"}
: ${GROUP:="nogroup"}

# Load the VERBOSE setting and other rcS variables
. /lib/init/vars.sh

# Define LSB log_* functions.
# Depend on lsb-base (>= 3.0-6) to ensure that this file is present.
. /lib/lsb/init-functions

#
# Function that starts the daemon/service
#
do_start()
{
    # Modify the file descriptor limit
    ulimit -n ${MAXFD}

    # Take care of pidfile permissions
    mkdir /var/run/$NAME 2>/dev/null || true
    chown "$USER:$GROUP" /var/run/$NAME

    # Return
    #   0 if daemon has been started
    #   1 if daemon was already running
    #   2 if daemon could not be started
    start-stop-daemon --start --quiet --pidfile $PIDFILE --chuid $USER:$GROUP --exec $DAEMON --test > /dev/null \
        || return 1
    start-stop-daemon --start --quiet --pidfile $PIDFILE --chuid $USER:$GROUP --exec $DAEMON -- \
        -c "$CONFFILE" -u -f $PIDFILE $DAEMON_ARGS \
        || return 2
}

#
# Function that stops the daemon/service
#
do_stop()
{
    # Return
    #   0 if daemon has been stopped
    #   1 if daemon was already stopped
    #   2 if daemon could not be stopped
    #   other if a failure occurred
    start-stop-daemon --stop --quiet --retry=TERM/5 --pidfile $PIDFILE --exec $DAEMON
    RETVAL="$?"
    [ "$RETVAL" = 2 ] && return 2
    # Wait for children to finish too if this is a daemon that forks
    # and if the daemon is only ever run from this initscript.
    # If the above conditions are not satisfied then add some other code
    # that waits for the process to drop all resources that could be
    # needed by services started subsequently.  A last resort is to
    # sleep for some time.
    start-stop-daemon --stop --quiet --oknodo --retry=KILL/5 --exec $DAEMON
    [ "$?" = 2 ] && return 2
    # Many daemons don't delete their pidfiles when they exit.
    rm -f $PIDFILE
    return "$RETVAL"
}


case "$1" in
    start)
        [ "$VERBOSE" != no ] && log_daemon_msg "Starting $DESC " "$NAME"
        do_start
        case "$?" in
            0|1) [ "$VERBOSE" != no ] && log_end_msg 0 ;;
        2) [ "$VERBOSE" != no ] && log_end_msg 1 ;;
    esac
    ;;
stop)
    [ "$VERBOSE" != no ] && log_daemon_msg "Stopping $DESC" "$NAME"
    do_stop
    case "$?" in
        0|1) [ "$VERBOSE" != no ] && log_end_msg 0 ;;
    2) [ "$VERBOSE" != no ] && log_end_msg 1 ;;
esac
;;
  status)
      status_of_proc "$DAEMON" "$NAME" && exit 0 || exit $?
      ;;
  restart|force-reload)
      log_daemon_msg "Restarting $DESC" "$NAME"
      do_stop
      case "$?" in
          0|1)
              do_start
              case "$?" in
                  0) log_end_msg 0 ;;
              1) log_end_msg 1 ;; # Old process is still running
          *) log_end_msg 1 ;; # Failed to start
      esac
      ;;
  *)
      # Failed to stop
      log_end_msg 1
      ;;
    esac
    ;;
*)
    echo "Usage: $SCRIPTNAME {start|stop|status|restart|force-reload}" >&2
    exit 3
    ;;
esac

:
```

> /etc/systemd/system/multi-user.target.wants/shadowsocks-libev.service
```
#  This file is part of shadowsocks-libev.
#
#  Shadowsocks-libev is free software; you can redistribute it and/or modify
#  it under the terms of the GNU General Public License as published by
#  the Free Software Foundation; either version 3 of the License, or
#  (at your option) any later version.
#
#  This file is default for Debian packaging. See also
#  /etc/default/shadowsocks-libev for environment variables.

[Unit]
Description=Shadowsocks-libev Default Client Service
Documentation=man:shadowsocks-libev(8)
After=network.target

[Service]
Type=simple
EnvironmentFile=/etc/default/shadowsocks-libev
User=nobody
Group=nogroup
LimitNOFILE=32768
ExecStart=/usr/bin/ss-local -c $CONFFILE $DAEMON_ARGS

[Install]
WantedBy=multi-user.target
```

### 参考文档
1. [ss-local 终端代理（gfwlist） | Otokaze's Blog](https://www.zfl9.com/ss-local.html)

## 参考文档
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