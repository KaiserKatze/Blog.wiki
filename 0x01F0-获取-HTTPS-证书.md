# 使用 Let's Encrypt 证书

## 安装 certbot

> 参考 [Nginx on Debian 9 (stretch)](https://certbot.eff.org/#debianstretch-nginx)

```bash
sudo apt install certbot
```

## 在 Nginx 上安装 LetsEncrypt 证书

目前 Nginx 不支持自动安装（证书），所以你需要在生成证书后在 Nginx 配置文件中手动添加证书。

接下来有三种方式可以生产证书。

第一种方法要求首先使用 `sudo nginx -s stop` 关闭正在运行的 Nginx 服务以释放 certbot 需要的 443 端口，
但你可以与 certbot 以交互方式确定 HTTPS 证书的相关设置：

```bash
sudo certbot certonly
```

第二种方法也要求关闭 Nginx 服务，但你必须一开始在 certbot 命令中输入所有选项：

```bash
sudo certbot certonly --standalone -d example.com -d www.example.com
```

第三种方法则不要求关闭 Nginx 服务，但同样也要求你必须一开始在 certbot 命令中输入所有选项：

```bash
sudo certbot certonly --webroot -w /var/www/example -d example.com -d www.example.com -w /var/www/thing -d thing.is -d m.thing.is
```

这里我们采用第二种方法，先关闭 Nginx 服务

```bash
sudo service nginx stop
# 或者
sudo nginx -s quit
```

再运行 certbot 即可。

一旦运行 certbot，它会向证书颁发机构的服务器发出测试申请。
收到申请后，服务器会向本机发送数据包、进行各种测试。
一旦测试成功，certbot 会提示你获得的 HTTPS 证书在什么地方。

以下是获取 HTTPS 证书的成功输出样本：

```
$ sudo certbot certonly --standalone -d example.com
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Obtaining a new certificate
Performing the following challenges:
http-01 challenge for example.ml
Waiting for verification...
Cleaning up challenges
Generating key (2048 bits): /etc/letsencrypt/keys/0000_key-certbot.pem
Creating CSR: /etc/letsencrypt/csr/0000_csr-certbot.pem

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at
   /etc/letsencrypt/live/example.com/fullchain.pem. Your cert will
   expire on {YYYY-MM-DD}. To obtain a new or tweaked version of this
   certificate in the future, simply run certbot again. To
   non-interactively renew *all* of your certificates, run "certbot renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:    https://letsencrypt.org/donate
   Donating to EFF:                     https://eff.org/donate-le
```

## 常见问题

使用 Certbot 获取 HTTPS 证书时，本地 Certbot 客户端会进行各项测试，因此会绑定特定端口（HTTP 对应的 80 端口、HTTPS 对应的 443 端口）。
为使 Certbot 测试成功，你需要开启防护墙，允许数据包经由指定端口出入；
使用某些方法获取 HTTPS 证书时，可能还要保证指定端口处于空闲状态，使得 Certbot 能够成功进行绑定。

另外，切记准确设置好 DNS 记录。
特别是当你刚刚更换过主机 IP 地址以后，千万不要忘记给你的域名更改 IP 记录。
由于在实际互联网中，DNS 缓冲非常厚重，刷新 DNS 记录耗时很久。
因此使用 Certbot 获取 HTTPS 证书，应当在更新好 DNS 记录以后。

## 支持新域名
假如有一天你希望更新 HTTPS 证书，以支持新的域名（比如 `newsubdomain.example.com`）；
只需要先关闭 Nginx 服务，再执行以下命令即可：

```bash
# 注意每个域名前都必须要由 -d 引导！
# 扩展时，要列出所有域名（包括老域名和新域名），
# 没有被列出的老域名会被 certbot 从证书中删除！
sudo certbot certonly --standalone -d example.com -d www.example.com -d newsubdomain.example.com
```

以下是运行成功输出样本：

```
$ sudo certbot certonly --standalone -d example.com -d www.example.com -d newsubdomain.example.com
Saving debug log to /var/log/letsencrypt/letsencrypt.log

-------------------------------------------------------------------------------
You have an existing certificate that contains a portion of the domains you
requested (ref: /etc/letsencrypt/renewal/example.com.conf)

It contains these names: example.com

You requested these names for the new certificate: example.com, www.example.com,
newsubdomain.example.com.

Do you want to expand and replace this existing certificate with the new
certificate?
-------------------------------------------------------------------------------
(E)xpand/(C)ancel: E
Renewing an existing certificate
Performing the following challenges:
tls-sni-01 challenge for example.com
http-01 challenge for www.example.com
http-01 challenge for newsubdomain.example.com
Waiting for verification...
Cleaning up challenges
Generating key (2048 bits): /etc/letsencrypt/keys/0004_key-certbot.pem
Creating CSR: /etc/letsencrypt/csr/0004_csr-certbot.pem

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at
   /etc/letsencrypt/live/example.com/fullchain.pem. Your cert will
   expire on {YYYY-MM-DD}. To obtain a new or tweaked version of this
   certificate in the future, simply run certbot again. To
   non-interactively renew *all* of your certificates, run "certbot
   renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
```

## 查看日志

Certbot 默认会将日志文件生成为 `/var/log/letsencrypt/letsencrypt.log`。

## 配置服务器

成功获取 HTTPS 证书后，你就可以在自己的服务器上提供 HTTPS 服务了。具体配置步骤参见【[0x0102 Nginx 服务器 - 配置 HTTPS 服务](https://github.com/donizyo/Blog/wiki/0x0102-Nginx-%E6%9C%8D%E5%8A%A1%E5%99%A8/_edit#%E9%85%8D%E7%BD%AE-https-%E6%9C%8D%E5%8A%A1)】！

## 手动更新

运行 `sudo certbot renew` 进行手动更新，输出结果应该为：
```
$ sudo certbot renew
Saving debug log to /var/log/letsencrypt/letsencrypt.log

-------------------------------------------------------------------------------
Processing /etc/letsencrypt/renewal/example.com.conf
-------------------------------------------------------------------------------
Cert is due for renewal, auto-renewing...
Renewing an existing certificate
Performing the following challenges:
tls-sni-01 challenge for example.com
Waiting for verification...
Cleaning up challenges
Generating key (2048 bits): /etc/letsencrypt/keys/0002_key-certbot.pem
Creating CSR: /etc/letsencrypt/csr/0002_csr-certbot.pem

-------------------------------------------------------------------------------
new certificate deployed without reload, fullchain is
/etc/letsencrypt/live/example.com/fullchain.pem
-------------------------------------------------------------------------------

Congratulations, all renewals succeeded. The following certs have been renewed:
  /etc/letsencrypt/live/example.com/fullchain.pem (success)
```

如果出现以下问题，

```
$ sudo certbot renew --dry-run
Saving debug log to /var/log/letsencrypt/letsencrypt.log

-------------------------------------------------------------------------------
Processing /etc/letsencrypt/renewal/example.com.conf
-------------------------------------------------------------------------------
Cert is due for renewal, auto-renewing...
Renewing an existing certificate
Performing the following challenges:
tls-sni-01 challenge for example.com

-------------------------------------------------------------------------------
The program nginx (process ID 591) is already listening on TCP port 443. This
will prevent us from binding to that port. Please stop the nginx program
temporarily and then try again. For automated renewal, you may want to use a
script that stops and starts your webserver. You can find an example at
https://certbot.eff.org/docs/using.html#renewal . Alternatively you can use the
webroot plugin to renew without needing to stop and start your webserver.
-------------------------------------------------------------------------------
Cleaning up challenges
Attempting to renew cert from /etc/letsencrypt/renewal/example.com.conf produced                             an unexpected error: At least one of the required ports is already taken.. Skipp                             ing.
** DRY RUN: simulating 'certbot renew' close to cert expiry
**          (The test certificates below have not been saved.)

All renewal attempts failed. The following certs could not be renewed:
  /etc/letsencrypt/live/example.com/fullchain.pem (failure)
** DRY RUN: simulating 'certbot renew' close to cert expiry
**          (The test certificates above have not been saved.)
1 renew failure(s), 0 parse failure(s)
```
说明你忘记释放网络端口了！

终止 `nginx` 等占用端口的进程，重新运行一次 `sudo certbot renew` 指令。

## 自动更新

在配置自动更新之前，首先应该运行 `sudo certbot renew --dry-run` 查看是否有任何错误。

以下是空运行（dry-run）成功输出样本：
```
$ sudo certbot renew --dry-run
Saving debug log to /var/log/letsencrypt/letsencrypt.log

-------------------------------------------------------------------------------
Processing /etc/letsencrypt/renewal/example.com.conf
-------------------------------------------------------------------------------
Cert not due for renewal, but simulating renewal for dry run
Renewing an existing certificate
Performing the following challenges:
http-01 challenge for example.com
Waiting for verification...
Cleaning up challenges
Generating key (2048 bits): /etc/letsencrypt/keys/0001_key-certbot.pem
Creating CSR: /etc/letsencrypt/csr/0001_csr-certbot.pem
** DRY RUN: simulating 'certbot renew' close to cert expiry
**          (The test certificates below have not been saved.)

Congratulations, all renewals succeeded. The following certs have been renewed:
  /etc/letsencrypt/live/example.com/fullchain.pem (success)
** DRY RUN: simulating 'certbot renew' close to cert expiry
**          (The test certificates above have not been saved.)

IMPORTANT NOTES:
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.
```

> 可以注意到，空运行后，certbot 会生成新的密匙（key）和[凭证签发请求文件（csr）](https://en.wikipedia.org/wiki/Certificate_signing_request)！

如果没有发现任何错误，就可以添加运行 `certbot renew` 的 `cron` 或 `systemd` 任务。

Let's Encrypt 官方文档建议自动更新应**每两天进行一次**。

由于本章中采用的 certbot 安装方法是直接使用 `apt` 安装发行版。所以 certbot 已经自带了自动更新计划。你可以通过执行以下命令确认：
```bash
systemctl list-timers | grep 'certbot.service'
```
如果一切正常，上述命令会产生如下输出：
```
Thu 2019-04-16 08:29:42 CST  7h left  Wed 2019-04-15 20:53:45 CST  3h 55min ago certbot.timer                certbot.service
```

### 参考资料
1. [User Guide — Certbot 0.26.0.dev0 documentation - Automated Renewals](https://certbot.eff.org/docs/using.html#automated-renewals)

以添加 systemd 任务为例，
首先创建文件 `/etc/systemd/system/certbot.service`
```systemd
[Unit]
Description=Let's Encrypt Auto-renewal

[Service]
Type=oneshot
# 使用下面这一行会使 Certbot 在每次更新时立即重启（reload） Nginx 服务
#ExecStart=/usr/bin/certbot renew --quiet --agree-tos
# 使用下面这一行会使 Certbot 在每次更新成功后重启（reload） Nginx 服务
ExecStart=/usr/bin/certbot renew --renew-hook "/bin/systemctl --no-block reload nginx" --quiet --agree-tos
```
接着创建文件 `/etc/systemd/system/certbot.timer`
```systemd
[Unit]
Description=Twice Daily Renewal of Let's Encrypt's Certificates

[Timer]
OnCalendar=daily
RandomizedDelaySec=1day
Persistent=true

[Install]
WantedBy=timers.target
```
完成所有配置文件以后，激活并运行计时器：
```bash
systemctl daemon-reload
systemctl start certbot.timer
systemctl enable certbot.timer
```
若要查看计时器是否成功启动，可以使用以下命令：
```bash
systemctl list-timers certbot.timer
```

## 配置文件 `example.com.conf`

certbot 会自动生成一个配置文件，其内容大致如下：
```certbot-conf
version = 0.10.2
archive_dir = /etc/letsencrypt/archive/example.com
cert = /etc/letsencrypt/live/example.com/cert.pem
privkey = /etc/letsencrypt/live/example.com/privkey.pem
chain = /etc/letsencrypt/live/example.com/chain.pem
fullchain = /etc/letsencrypt/live/example.com/fullchain.pem

[renewalparams]
authenticator = <authenticator>
installer = <installer>
account = abcdefg1234567
```
其中，`authenticator` 和 `installer` 在不同 Web 服务器架构下有不同的值：

|        | `authenticator` | `installer` |
| ------ | --------------- | ----------- |
| Nginx  | standalone      | None        |
| Apache | apache          | apache      |

# 自签发证书

## 制作 CA 证书

```bash
# 制作 CA 私匙
openssl genrsa -des3 -out ca.key 2048
# 制作 CA 无密码私匙
openssl rsa -in ca.key -out ca_decrypted.key
# 制作 CA 的证书：
openssl req -new -x509 -days 365 -key ca.key -out ca.crt
```

## 制作网站证书，并用 CA 签名认证

```bash
# 制作网站私匙
openssl genrsa -des3 -out example.com.pem 2048
# 制作网站无密码私匙
openssl rsa -in example.com.pem -out example.com.key
# 生成签名请求
# 在 `common name` 中填入网站域名，
# 如填入 example.com 来生成网站证书，
# 或填入 *.example.com 来生成所有二级域名可用的网站证书。
openssl req -new -key example.com.pem -out example.com.csr
# 用 CA 进行签名
# 其中 policy 选项允许签名 CA 和 网站证书有不同的国家、地名等信息，days 选项是签名时限。
openssl ca -policy policy_anything -days 3650 -cert ca.crt -keyfile ca.key -in example.com.csr -out example.com.crt
```

如果在执行签名命令时，出现 `unable to open '../CA/index.txt'` 的错误，
可以通过修改 '../tls/openssl.cnf' 中 `dir = ./CA`，然后：

```bash
mkdir -p CA/newcerts
touch CA/index.txt
touch CA/serial
echo "01" > CA/serial
```

再重新执行签名命令。

最后，把 ca.crt 的内容粘贴到 example.com.crt 后面，这是因为某些浏览器不支持：

```bash
cp example.com.crt example.com.crt.bak
cat ca.crt >> example.com.crt
```

# 查看证书
```bash
# 打印出证书的内容：
openssl x509 -in cert.pem -noout -text
# 打印出证书的系列号
openssl x509 -in cert.pem -noout -serial
# 打印出证书的拥有者名字
openssl x509 -in cert.pem -noout -subject
# 以RFC2253规定的格式打印出证书的拥有者名字
openssl x509 -in cert.pem -noout -subject -nameopt RFC2253
# 在支持UTF8的终端一行过打印出证书的拥有者名字
openssl x509 -in cert.pem -noout -subject -nameopt oneline -nameopt -escmsb
# 打印出证书的MD5特征参数
openssl x509 -in cert.pem -noout -fingerprint
# 打印出证书的SHA特征参数
openssl x509 -sha1 -in cert.pem -noout -fingerprint
# 把PEM格式的证书转化成DER格式
openssl x509 -in cert.pem -inform PEM -out cert.der -outform DER
# 把一个证书转化成CSR
openssl x509 -x509toreq -in cert.pem -out req.pem -signkey key.pem
# 给一个CSR进行处理，颁发字签名证书，增加CA扩展项
openssl x509 -req -in careq.pem -extfile openssl.cnf -extensions v3_ca -signkey key.pem -out cacert.pem
# 给一个CSR签名，增加用户证书扩展项
openssl x509 -req -in req.pem -extfile openssl.cnf -extensions v3_usr -CA cacert.pem -CAkey key.pem -CAcreateserial
# 查看csr文件细节：
openssl req -in my.csr -noout -text
```

## 参考文档
1. [openssl查看证书细节-小酌-51CTO博客](https://blog.51cto.com/colinzhouyj/1566250)

# 参考文档
1. [为nginx配置https并自签名证书](http://blog.creke.net/762.html)
2. [Certbot - All Instructions](https://certbot.eff.org/all-instructions/)
3. [Let's encrypt with Nginx and systemd timers for renewal](https://myshell.co.uk/blog/2017/02/lets-encrypt-with-nginx-and-systemd-timers-for-renewal/)
4. [Let’s Encrypt - Archlinux](https://wiki.archlinux.org/index.php/Let%E2%80%99s_Encrypt)
5. [Certbot - Terms of Service](https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf)