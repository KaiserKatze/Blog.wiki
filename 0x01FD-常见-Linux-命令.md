### 查看内核版本和发行版本
##### 查看内核版本
```bash
cat /proc/version
```
```bash
uname -a
```
##### 查看发行版本
```bash
lsb_release -a
```
```bash
cat /etc/issue
```

### 查看服务器基本信息
```bash
# 查看服务器运行时间
uptime

# 查看已挂载的文件系统
mount

# 查看系统日期/时间
date

# 查看日历
cal

# 查看当前用户 ID 及其用户组
id

# 查看当前用户 ID
whoami

# 查看当前在线用户
who

# 查看登录记录
last

# 查看命令行输入记录
history

# 查看当前/工作目录路径
pwd

# 查看系统运行情况
top

# 查看硬件及 Boot 消息
dmesg
# 查看 CPU 模型
cat /proc/cpuinfo
# 查看硬件内存
cat /proc/meminfo
# 查看中断数（每 CPU 每 I/O 设备）
cat /proc/interrupts
# 列出块设备
lsblk
# 查看内存使用情况（以兆字节 MB 为单位）
free -m
# 列出 PCI 设备
lspci -tv
# 从 BIOS 获取硬件信息
dmidecode
# 获取 SATA/IDE 设备参数
hdparm
# 搜索硬盘坏块
badblocks
```

### 常用命令
```bash
# 查看主机名称
hostname

# 临时修改主机名称
hostname <newhostname>

# 永久修改主机名称
sudo vi /etc/hostname

# 创建目录
mkdir <dir>

# 改变目录
cd <dir>
# 回到父目录
cd ..

# 查看目录内容
ls <dir>

# 根据文件名搜索
find

# 根据文件内容搜索
grep

# 下载文件
wget
```

### Bash 快捷键及特殊命令
|命令|意义|
| --- | --- |
|`Ctrl+C`|
|`!!`|重新执行上一条命令|
|`!abc`|重新执行最近一次以`abc`开头的命令|
|`!$`|返回上一条命令的最后一个参数|
|`!*`|返回上一条命令的所有参数|
|`^abc^123`|把上一条命令中`abc`字样替换为`123`后重新执行|

### 输入与输出
|命令|意义|
|-|-|
|`cmd < file`|把文件作为输入|
|`cmd > file`|将标准输出（stdout）覆盖到文件|
|`cmd >> file`|将标准输出（stdout）附加到文件|
|`cmd 2> file`|将错误输出（stderr）覆盖到文件|
|`cmd > /dev/null`|抛弃标准输出|
|`cmd &> /dev/null`|抛弃所有输出|
|`cmd1 | cmd2`|将 cmd1 的标准输出作为 cmd2 的输入|
|`cmd1 |& cmd2`|将 cmd1 的错误输出作为 cmd2 的输入|

### 条件控制
|命令|意义|
|-|-|
|`cmd1 && cmd2`|仅当 cmd1 执行成功后，执行 cmd2|
|`cmd1 \|\| cmd2`|仅当 cmd1 执行失败后，执行 cmd2|
|`cmd &`|在后台执行 cmd|

### 查看默认 DNS 服务器
```bash
cat /etc/resolv.conf
```
```bash
nslookup 127.0.0.1 | grep Server | grep -o '[0-9\.]\+'
```

### System V 服务
```bash
# 显示所有失败服务
sudo systemctl --failed
# 显示服务状态
sudo systemctl status <service.name>
# 开始服务（一般情况*）
sudo service <service.name> start
# 停止服务（一般情况*）
sudo service <service.name> stop
```

### 套件安装和管理
服务器上主要的应用管理需求，大致有 Debian 套件、Python 套件、JavaScript 套件等。

| 操作 | 查看 | 安装 | 卸载 | 升级 |
|---|---|---|---|---|
|APT|`dpkg -l`|`sudo apt install <pkg>`|`sudo apt remove <pkg>`|`sudo apt upgrade <pkg>`|
|PIP|`pip list`|`sudo pip install <module>`|`sudo pip uninstall <module>`|`sudo pip install -U <module>`|
|NPM|`npm ls`|`npm install -g <package>`|`npm uninstall -g <package>`|`npm update -g <package>`|

> 缺少 `pip install` 命令会把 python 套件安装到 `~/.local/lib/python2.7/site-packages/` 目录下，
> 而不是 `/usr/local/lib/python2.7/dist-packages/` 目录下。

#### `apt`
按名称、描述搜索套件：
```bash
apt search <pkg>
```

#### `pip` 与 `pip3`
在 Debian/Ubuntu 操作系统上，`pip` 命令是用来安装和管理 Python 2 套件的，`pip3` 命令时用来安装和管理 Python 3 套件的。

### 参考文档
1. [What is the difference between apt and apt-get?](https://askubuntu.com/questions/445384/what-is-the-difference-between-apt-and-apt-get)
2. [apt Manual](https://linux.die.net/man/8/apt)
3. [pip Documentation](https://pip.pypa.io/en/stable/)
4. [npm Documentation](https://docs.npmjs.com/)
5. [xinetd.conf(5)](https://linux.die.net/man/5/xinetd.conf)