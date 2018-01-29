### 安装
```bash
sudo apt-get install apache2
sudo apt-get install apache2-dev
sudo apt-get install libapache2-mod-wsgi

sudo apachectl start
sudo apachectl stop
```
### 常用命令
查看已经加载的模块：
```bash
apachectl -t -D DUMP_MODULES
```
启用模块：
```bash
sudo a2enmod <mod_name>
```
关闭模块：
```bash
sudo a2dismod <mod_name>
```
启用站点：
```bash
sudo a2ensite <site_name>
```
关闭站点：
```bash
sudo a2dissite <site_name>
```
>建议关闭默认 HTTP 站点 `000-default` 以强制使用 HTTPS 服务。

### 设置 Apache 服务器名称和端口
修改 `/etc/apache2/apache2.conf`
```apache
ServerName 127.0.0.1
```
编辑 `/etc/apache2/ports.conf` 设置要侦听的端口：
```apache
# 80 端口已经交由 nginx 代理，Apache 不应继续侦听。
#Listen 80

<IfModule ssl_module>
    Listen 127.0.0.1:8000
</IfModule>
<IfModule mod_gnutls.c>
    Listen 127.0.0.1:8000
</IfModule>
```
### 配置虚拟主机（Virtual Host）
编辑 `/etc/apache2/sites-available/default.conf` 设置虚拟主机：
```apache
# 只侦听本地回环界面，从前端服务器（nginx）获取请求
<VirtualHost 127.0.0.1:8000>
    ServerName example.com
    ServerAlias test.com
    ServerAdmin admin@localhost
    DocumentRoot "/var/www/html"
    <Directory /var/www>
        Options -Indexes FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>
</VirtualHost>
```

### 保障 Apache 服务器安全
##### 安装模组 `security` 和 `evasive`
```bash
sudo apt-get install libapache2-modsecurity
sudo apt-get install libapache2-mod-evasive
```

### 参考文档
1. [Apache Core Features](https://httpd.apache.org/docs/2.4/mod/core.html)
2. [Apache Module mod_rewrite](https://httpd.apache.org/docs/2.4/mod/mod_rewrite.html)