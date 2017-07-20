#### 安装 git
```bash
sudo apt-get install git
```
#### 创建 git 用户
```bash
sudo useradd -m -d /home/git -s /usr/bin/git-shell git
```
如此你就创建了一个以`/home/git`为主目录(Home directory)、以 git-shell 为默认登陆命令行(Login shell)，名叫 git 的用户。
如果你以后希望停止 git 服务，可以考虑删除该用户：
```bash
sudo userdel -r git
```
#### 创建密匙对
由于 git-shell 无法通过密码登陆服务器，你必须生成自己的密匙对，将私匙留在本机，将公匙导入`/home/git/.ssh/authorized_keys`。
然后你可以在本机输入如下指令，测试是否成功导入密匙对：
```bash
ssh -vT git@<YourServerIP>
```
#### 手动初始化 git 仓库
使用`mkdir`和`cd`指令创建并进入你的 git 仓库目录，然后进行初始化：
```bash
sudo git init
```
完成初始化后你需要改变这个目录的权限设置，使得 git 用户能够读写该目录的所有内容：
```bash
sudo chown -R git:git .
```
接下来，你只需要在客户端克隆这个仓库即可：
```bash
git clone git@<YourServerIP>:/<PrivateGitRepository>
```