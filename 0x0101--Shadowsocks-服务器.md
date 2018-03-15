>[Shadowsocks](https://github.com/shadowsocks/shadowsocks) 是一款应用软件，实现 [SOCKS5](https://en.wikipedia.org/wiki/SOCKS) 框架；可以方便而安全地穿透防火墙，实现客户端与服务端之间的 TCP 和 UDP 通信。

### 架设 Shadowsocks 服务端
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

### 换用 `shadowsocks-libev`
shadowsocks libev版本的特点是内存占用小（600k左右），低 CPU 消耗。
#### 使用程序包
```bash
# Debian 9
sudo sh -c 'printf "deb http://deb.debian.org/debian stretch-backports main" > /etc/apt/sources.list.d/stretch-backports.list'
sudo apt update
sudo apt -t stretch-backports install shadowsocks-libev
```

#### 测试运行
```bash
ss-server -c /etc/shadowsocks-libev/config.json -u
```

#### 后台运行
```bash
# 开启
sudo service shadowsocks-libev start
```

### 预防暴力破解密码
预防暴力破解 Shadowsocks 服务密码：
```bash
tail -F /var/log/shadowsocks.log | python autoban.py >log 2>log &
```
安装 denyhosts 预防暴力破解 ssh 密码：
```bash
sudo apt-get install denyhosts
```

### 参考文档
1. [SOCKS Protocol Version 5 (RFC 1928)](https://tools.ietf.org/html/rfc1928)
2. [SOCKS Method Value](http://www.iana.org/assignments/socks-methods/socks-methods.xhtml)
3. [Username/Password Authentication for SOCKS V5 (RFC 1929)](https://tools.ietf.org/html/rfc1929)
4. [GSS-API Authentication Method for SOCKS Version 5 (RFC 1961)](https://tools.ietf.org/html/rfc1961)
5. [Challenge-Handshake Authentication Protocol for SOCKS V5](https://tools.ietf.org/html/draft-ietf-aft-socks-chap-01)
6. [Securing Public Shadowsocks](https://github.com/shadowsocks/shadowsocks/wiki/Securing-Public-Shadowsocks-Server)