# 概述
运行 nginx 后，你可以通过 `ps -ef | grep nginx` 观察到一个主进程（master process）和多个工作进程（worker process）。

主进程负责读取配置文件，以及维护工作进程。

工作进程则负责真正的请求处理。工作进程数可以在配置文件中定义，也可以根据 CPU 核数目自动调节。

## 参考文档
1. [nginx documentation](https://nginx.org/en/docs/)

# 安装

## 通过包管理工具安装

```bash
apt install nginx-full
```

## 通过编译源代码安装

### 下载源代码

首先你需要下载 Nginx 源代码。如下图，你需要点击红色方框内的链接进行下载。

![Nginx 源代码下载界面](https://user-images.githubusercontent.com/2248674/57230470-fe6da480-704a-11e9-9812-c7833726fa99.png)

下载好源代码压缩包以后，解压压缩包。

```bash
tar -xvf nginx-X.XX.X.tar.gz
cd nginx-X.XX.X/
```

### 编译安装 openssl

如果你需要 Nginx 的 ssl 模块，那么你就必须下载 openssl 源代码并编译安装。
在 [openssl 官网](https://www.openssl.org/) 可以找到下载链接：

![OpenSSL 官网](https://user-images.githubusercontent.com/2248674/57233122-a174ed00-7050-11e9-9cfd-4904851fbc67.png)

### 编译安装 pcre
如果你需要 Nginx 的 rewrite 模块，那么你就必须首先下载 pcre 源代码并编译安装。
在 [pcre 官网](https://www.pcre.org/)可以找到下载链接：

![pcre 官网](https://user-images.githubusercontent.com/2248674/57231059-53f68100-704c-11e9-875c-b40ce65b02c0.png)

这里我们选择通过 FTP 下载所需源代码：

![pcre FTP](https://user-images.githubusercontent.com/2248674/57231170-9a4be000-704c-11e9-8d56-a9246d3c664d.PNG)

选择最新的 pcre 发行版下载即可。
解压 pcre 源代码压缩包后，进入目录运行 `./configure` 再运行 `make && sudo make install`。
默认 pcre 安装目录为 `/usr/local/lib`。

### 编译安装 zlib

![zlib 官网](https://user-images.githubusercontent.com/2248674/57241227-1b15d680-7063-11e9-8bbb-c0ab945f5a27.png)

### 运行自动配置程序
```bash
./configure --with-pcre=<pcre-path>
```
其中，`<pcre-path>` 是 `/usr/local/lib`。

### 综述
```bash
mkdir -p /home/donizyo/App/nginx
cd /home/donizyo/App/nginx

# OpenSSL
curl -sLRO https://www.openssl.org/source/openssl-1.1.1b.tar.gz
tar -xf openssl-1.1.1b.tar.gz
cd openssl-1.1.1b
./config --prefix=/usr/local/openssl  --openssldir=/usr/local/openssl/conf
make && sudo make install
cd ..

# pcre
curl -sLRO https://ftp.pcre.org/pub/pcre/pcre-8.43.tar.gz
tar -xf pcre-8.43.tar.gz
cd pcre-8.43
./configure --prefix=/usr/local/pcre/
make && sudo make install
cd ..

# zlib
curl -sLRO http://www.zlib.net/zlib-1.2.11.tar.gz
tar -xf zlib-1.2.11.tar.gz
cd zlib-1.2.11
./configure --prefix=/usr/local/zlib
make && sudo make install
cd ..

# Nginx
curl -sLRO http://nginx.org/download/nginx-1.16.0.tar.gz
tar -xf nginx-1.16.0.tar.gz
cd nginx-1.16.0
git clone https://github.com/arut/nginx-rtmp-module
./configure --user=www-data --group=www-data \
    --prefix=/usr/local/nginx \
    --with-http_ssl_module \
    --with-openssl=/home/donizyo/App/nginx/openssl-1.1.1b \
    --with-pcre=/home/donizyo/App/nginx/pcre-8.43 \
    --with-zlib=/home/donizyo/App/nginx/zlib-1.2.11 \
    --add-module=/home/donizyo/App/nginx/nginx-1.16.0/nginx-rtmp-module \
    --with-http_stub_status_module --with-threads
make && sudo make install
```

### 参考文档
1. [源码编译nginx - 个人文章 - SegmentFault 思否](https://segmentfault.com/a/1190000014783064#articleHeader1)

## 检查安装结果
安装完成后，可以使用以下命令测试 Nginx 是否安装成功：
```bash
which nginx
nginx -V
```

# 常用命令

## 启动 nginx 服务
```bash
service nginx start
```
或者
```bash
# `-g` 选项可以设定全局指令：
nginx [-g "daemon on; master_process on;"]
```

## 关闭 nginx 服务
```bash
service nginx stop
```
或者
```bash
# 快速关闭 nginx 服务器
nginx -s stop
```
或者
```bash
# 正常关闭 nginx 服务器（等到工作进程处理完现有所有请求以后）
nginx -s quit
```

**注意：**
以上这个命令应当在（与启动 nginx）相同用户下执行。
除此以外，还可以用诸如 `kill` 等 Unix 工具将信号直接送抵 nginx 进程。
你可以在 `/usr/local/nginx/logs/` 目录或 `/var/run/` 目录下找到名为 `nginx.pid` 的写有进程 ID 的文件。
从而你可以通过使用 `kill -s QUIT <pid>` 来终止 nginx 进程。

```bash
kill -KILL $( cat /run/nginx.pid )
```

## 检测 nginx 配置文件
```bash
nginx -t

# 如果想要抑制消除非报错消息，可以再加一个参数：
nginx -tq
```

## 重载 nginx 配置文件
```bash
nginx -s reload
```

## 重开 nginx 日志文件
```bash
nginx -s reopen
```

## 检查 nginx 运行状态
```bash
systemctl status nginx.service
```

## 检查 nginx 端口占用状况
```bash
netstat -lnp | grep 'nginx'
```

## 参考文档
1. [NGINX systemd service file](https://www.nginx.com/resources/wiki/start/topics/examples/systemd/)

# 配置文件
>Debian上默认位于 `/etc/nginx/nginx.conf`；
>其他系统上可能位于 `/usr/local/nginx/conf` 或 `/usr/local/etc/nginx`

通过使用 `apt` 安装的 Nginx 通常带有一些预先设定的文件，例如 `/etc/nginx/sites-enabled/default`, `/etc/nginx/sites-available/default` 等；其中前者是后者的[软链接](https://en.wikipedia.org/wiki/Symbolic_link)（Soft link，也称 Symbolic link；与之相对的，还有 [硬链接/Hard link](https://en.wikipedia.org/wiki/Hard_link)），两者共同实现了对 HTTP 服务器的表述。

一般而言，在 Nginx 在 Debian 上的发行版更新时，这些文件可能也会随之发生更改。因此上述文件仅供开发人员在入门阶段用于测试、学习 Nginx，而不应在生产服务器上使用！为了防止更新后，你原有的配置文件被抹除，你应该避免直接在这些文件上进行修改。

**也就是说**：你应该删除 `/etc/nginx/sites-enabled/default` 这个软链接。在目录 `/etc/nginx/sites-available/` 中新建一个文件用于定义表述 HTTP 服务器，接着在 `/etc/nginx/sites-enabled/` 中创建上述文件的软链接。

```bash
# 创建指定文件的软链接
ln -s /path/to/file /path/to/symlink
# 创建或更新指定文件的软链接
ln -sf /path/to/file /path/to/symlink
# @see [How to symlink a file in Linux?](https://stackoverflow.com/questions/1951742/how-to-symlink-a-file-in-linux)
```

nginx 是由**模块**（module）构成的。

这些模块则由配置文件中的**指令**（directive）控制。

指令又分为**简单指令**（simple directive）和**块指令**（block directive）。

简单指令由名称和一系列由空格隔开和分号（`;`）结束的参数构成。

块指令结构与简单指令相似，但是它并非以分号结束，而是以一组由一对花括号（`{` 和 `}`）围起来的附加指令（additional instruction）结束。

如果一个块指令允许其花括号内含有指令，这就被称为语境（Context），比如 `events`，`http`，`server`，`location`。
配置文件中，那些不在任何语境中的指令，称为“处于主语境（main contxt）中”，`events` 和 `http` 指令属于主语境，`server` 指令在 `http` 语境中，`location` 指令在 `server` 语境中。

你可以在一行开头写入井号（#）来建立一**行**评论（comment）。

一般而言，一个配置文件中可以存在多个以服务器名和端口号相区别的不同 `server` 块。
`server` 语境下，`listen` 指令缺省时，nginx 服务器默认侦听 80 端口。如果已有进程正在侦听 80 端口，nginx 就会报错。
nginx 在为请求匹配好对应的服务器以后，会根据在 `server` 块中定义的 `location` 指令的参数，解析请求的 URI。
URI 成功匹配请求后会被附加到 `location` 块中的 `root` 指令指定的路径后，共同组成用于访问服务器资源的路径：
1. 如果有多个匹配的 `location` 块，nginx 会选择其中路径最长的；
2. 接下来 nginx 会检验正则表达式匹配 URI，如若成功 nginx 就会选择使用正则表达式的 `location` 指令；
3. 如果无法找到资源，nginx 会返回一个 404 错误。

**注意**：
```nginx
server {
    root /var/www;
    location / {
    }
}
```
与
```nginx
server {
    location / {
        root /var/www;
    }
}
```
具有相同的效果。

### 参考文档
1. [Understanding the Nginx Configuration File Structure and Configuration Contexts](https://www.digitalocean.com/community/tutorials/understanding-the-nginx-configuration-file-structure-and-configuration-contexts)
2. [Full Example Configuration | NGINX](https://www.nginx.com/resources/wiki/start/topics/examples/full/)

## 路径（location）

### 参考文档
1. [Understanding Nginx Server and Location Block Selection Algorithms](https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms)

## 拒绝 IP 直接访问
```nginx
server {
    listen 80;
    listen 443 ssl;

    server_name    "";
    return 444;
}
```
这样一来，凡是浏览器没有给明域名信息的，其连接请求都会被直接[**丢弃**](https://httpstatuses.com/444)。

## 把 HTTP 请求重定向至 HTTPS 服务（强制使用 443 端口）
```nginx
server {
    listen         80 default_server;
    listen         [::]:80;
    server_name    example.com;
    return         301 https://$server_name$request_uri;
}
```

## nginx 反向代理
nginx 的一个常见用途就是将它作为一个代理服务器（把自己接收的请求转发给被代理的后端服务器，从后端获取响应，再将回复转发回客户端/浏览器）。
以下面配置脚本为例：
```nginx
server {
    listen         443 default_server ssl http2;
    server_name    example.com;

    add_header     Strict-Transport-Security max-age=2592000; # HTTP 严格传输安全（HSTS）

    root           /var/www;
    include        https.conf;
    index          index.html index.htm;

    location / {
        proxy_set_header X-Real-IP  $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header Host $host;
        proxy_pass       http://127.0.0.1:8000;
    }

    location /wsgi {
        include          uwsgi_params;
        uwsgi_param      UWSGI_SCRIPT myDjangoApp;
        proxy_pass       http://127.0.0.1:8000;
    }
}
```
可以看出，当请求 URI 是 `/` 时，nginx 会把请求转交给后端（127.0.0.1）侦听 `8000` 端口的服务器。

## 配置 HTTPS 服务
如果你还没有 HTTPS 证书，请参考【[0x01F0 获取 HTTPS 证书](https://github.com/donizyo/donizyo.github.io/wiki/0x01F0-%E8%8E%B7%E5%8F%96-HTTPS-%E8%AF%81%E4%B9%A6)】！

假设你按【[0x01F0 获取 HTTPS 证书](https://github.com/donizyo/donizyo.github.io/wiki/0x01F0-%E8%8E%B7%E5%8F%96-HTTPS-%E8%AF%81%E4%B9%A6)】这一章所教授的方法，已经申请到了 example.com 专属的 HTTPS 证书；那么接下来这份配置文件（暂且称之为 `https.conf`）可以将你的 HTTPS 证书**导入**到 nginx 中：
```nginx
# Context: server

# 告知浏览器本服务器只接收 HTTPS 请求
# 添加这条语句尽管有时候会带来一些麻烦，但它可以提高 Nginx 服务器的安全性
# 其中的参数：
#  * max-age                有效时间，以“秒”为单位
#                           max-age=86400        有效时间一天
#                           max-age=604800       有效时间一周
#                           max-age=31536000     有效时间一年
#  * includeSubdomains      包括子域名
add_header Strict-Transport-Security "max-age=604800; includeSubdomains" always;

ssl_certificate         /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key     /etc/letsencrypt/live/example.com/privkey.pem;
ssl_session_timeout     1h;
ssl_session_cache       shared:SSL:50m;
ssl_session_tickets     off;
# OCSP Stapling
ssl_stapling            on;
ssl_stapling_verify     on;
#ssl_trusted_certificate /etc/letsencrypt/live/example.com/fullchain.pem;

# 在这里你可以加入其它 DNS 服务器
resolver                8.8.8.8 80.80.80.80 ipv6=off;
```

### 参考文档
1. [Mozilla SSL Configuration Generator](https://mozilla.github.io/server-side-tls/ssl-config-generator/?server=nginx-1.10.3&openssl=1.0.1f&hsts=yes&profile=modern)
2. [NGINX as a WebSocket](https://www.nginx.com/blog/websocket-nginx/)

## 配置 RTMP 服务

要想搭建 RTMP 服务，实现流媒体直播，就必须要求自行编译 Nginx 源代码，而不能使用包管理工具提供的 Nginx 安装包。
另外，你还需要自行编译 [RTMP 插件](https://github.com/arut/nginx-rtmp-module)。

### 参考文档
1. [使用 nginx 和 rtmp 插件搭建视频直播和点播服务器 - DoubleLi - 博客园](https://www.cnblogs.com/lidabo/p/6934700.html)
2. [利用nginx搭建RTMP视频点播、直播、HLS服务器 - cn三少 - 博客园](https://www.cnblogs.com/cnsanshao/p/6370938.html)
3. [All Versions - How to set up your own private RTMP server using nginx | Page 37 | Open Broadcaster Software](https://obsproject.com/forum/threads/how-to-set-up-your-own-private-rtmp-server-using-nginx.12891/page-37#post-393469)
4. [Real-Time Messaging Protocol (RTMP) specification | Adobe Developer Connection](https://www.adobe.com/devnet/rtmp.html)
5. [RFC 2326 - Real Time Streaming Protocol (RTSP)](https://tools.ietf.org/html/rfc2326)
6. [RTMP、RTSP、HTTP视频协议详解（附：直播流地址、播放软件）](http://www.hangge.com/blog/cache/detail_1325.html)
7. [HLS/RTMP协议入门 · 萤石开放平台API文档](https://open.ys7.com/doc/zh/readme/hls_rtmp.html)

# 参考文档
1. [Getting Started | NGINX](https://www.nginx.com/resources/wiki/start/)
2. [Pitfalls and Common Mistakes | NGINX](https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/)
3. [Nginx/DirectoryStructure - Debian Wiki](https://wiki.debian.org/Nginx/DirectoryStructure)