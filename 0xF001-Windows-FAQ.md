# 常用快捷键
| 快捷键 | 功能 |
| --- | --- |
| <kbd>Alt + Tab</kbd> | 快速切换窗口；按住<kdb>ALT</kdb>可以在多个窗口中选择 |
| <kbd>Win + D</kbd> | 快速切换到桌面，或切回原窗口布局 |
| <kbd>Win + M</kbd> | 最小化所有窗口 |
| <kbd>Win + R</kbd> | 打开“运行”对话框 |
| <kbd>Win + &uparrow;</kbd> <kbd>Win + &downarrow;</kbd> <kbd>Win + &leftarrow;</kbd> <kbd>Win + &rightarrow;</kbd> | 改变窗口位置、大小 |
| <kbd>Ctrl + Win + &leftarrow;</kbd> <kbd>Ctrl + Win + &rightarrow;</kbd> | 切换桌面 |
| <kbd>Win + Tab</kbd> | 切换桌面 |

# 在“运行”窗口运行具有管理员权限的命令行
首先按下 <kbd>Win + R</kbd> 打开“运行”对话框，
输入 `cmd` 或 `powershell`，
然后按下 <kbd>Ctrl + Shift + Enter</kbd>，
就可以运行具有管理员权限的命令行。


# 从零新建 Windows 管理员账户
在启动计算机时，按下功能键 <kbd>F8</kbd> 进入 Windows 系统高级选项菜单。

按动方向键，从菜单中选择“**带有命令提示符的安全模式**”，再按下回车键确认。

在进入登录界面后，打开命令行（CMD），输入以下指令：
```cmd
net user [name] [password] /add
net localgroup administratos [name] /add
```
以上两行命令的作用分别是：添加用户，将用户权限提升为管理员

## 参考文档
1. [高级启动选项（包括安全模式） - Windows 帮助](https://support.microsoft.com/zh-cn/help/17419/windows-7-advanced-startup-options-safe-mode)

# 修改隐藏用户的密码
按下 <kbd>Win + R</kbd> 组合键，输入 `mmc.exe` 以后按回车键确认。

![运行 mmc.exe](https://user-images.githubusercontent.com/2248674/49066942-96c25a80-f25d-11e8-968f-c2711ebeb5e0.png)

![Microsoft 管理控制台](https://user-images.githubusercontent.com/2248674/49067004-c1141800-f25d-11e8-8c04-514e5406d8c5.png)

打开 Microsoft 管理控制台窗口后，
点击菜单栏中的 **“文件”** 菜单并点击菜单中的 **“添加/删除管理单元”** （组合键 <kbd> Ctrl + M</kbd>）。

![添加或删除管理单元](https://user-images.githubusercontent.com/2248674/49067083-f9b3f180-f25d-11e8-961c-e2826fb272d4.png)

在 “添加或删除管理单元” 面板左侧，
找到并选中 **“本地用户和组”**，
点击 “添加” 按钮；

![选择目标机器](https://user-images.githubusercontent.com/2248674/49067092-fde00f00-f25d-11e8-8259-bb2cbb3540b2.png)

在弹出的 “选择目标机器” 面板上，
确认 “这个管理单元将始终管理” 区域选择的是 “本地计算机(运行此控制台的计算机)”， 
点击 “完成” 按钮关闭 “选择目标机器” 面板；

![添加或删除管理单元](https://user-images.githubusercontent.com/2248674/49067099-03d5f000-f25e-11e8-8365-fc0eabbed284.png)

再点击 “完成” 按钮关闭 “添加或删除管理单元” 面板。

![default](https://user-images.githubusercontent.com/2248674/49067106-0afcfe00-f25e-11e8-9618-eb580063843d.png)

这样就回到了 Microsoft 管理控制台窗口，
单击左侧 “控制台根节点” 下方 “本地用户和组(本地)” 中的 “用户”；

![点击用户](https://user-images.githubusercontent.com/2248674/49067189-48618b80-f25e-11e8-9422-012d8357bf2e.png)

从中间列表中，选中需要修改密码的用户，单击鼠标右键打开快捷菜单，
点击其中的 **“设置密码(S)...”**；

![设置密码](https://user-images.githubusercontent.com/2248674/49067370-d9d0fd80-f25e-11e8-9d51-69ace811ad2f.png)

点击 “继续”，进入密码修改界面，设置好新密码以后点击 “确认” 按钮。

![default](https://user-images.githubusercontent.com/2248674/49067423-08e76f00-f25f-11e8-8e46-363c6739b402.png)

最后要关闭 Microsoft 管理控制台窗口，选 “否” 即可。

![关闭 Microsoft 管理控制台窗口](https://user-images.githubusercontent.com/2248674/49067673-ab075700-f25f-11e8-82fe-239836a79036.png)

<h1 title="How to Rename User Profile Directory in Windows 10, 8 and 7">在 Windows 7 - 10 系统上重命名用户目录</h1>

<ol>
<li title="Log on to another Administrator account that is not the account being renamed.">
登录管理员账号，注意不要登录你想修改的账号；
</li>
<li title="Open the Windows Explorer and browse to the C:\Users folder. Right-click on your user account folder and rename it to whatever you like.">
打开资源管理器，转入 <code>C:\Users</code> 文件夹，用鼠标右键单击想要修改的账号的用户目录并重命名；<br>
<img src="https://user-images.githubusercontent.com/2248674/46722805-01690800-cca9-11e8-96a3-16c091d5a5e4.png">
</li>
<li title="Press the Windows key + R to open the Run box. Type regedit and hit Enter.">
在键盘上按下组合键 <kbd><img src="http://i.stack.imgur.com/Rfuw7.png"> + R</kbd>，打开“运行”窗口，输入 <code>regedit</code> 再按下回车键；
</li>
<li title="When the Registry Editor opens, navigate to the following registry location:">
打开注册表编辑器以后，定位到如下所示的位置：<br>
<pre>HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList\</pre>
</li>
<li title="Under the ProfileList subkey you will find a few subfolders (starting with ‘S-1-5-‘) that are named with the SID of Windows user accounts. Find the SID for your user account whose profile folder you just renamed. You can simply open each subfolder and check the ProfileImagePath path for the correct one.">
在 <code>ProfileList</code> 子键，你会发现好几个子文件夹（以“S-1-5-”开头的），并且它们都是以 Windows 用户账户的 SID 命名的；从中找出与你刚刚重命名的用户目录对应用户账户的 SID；你可以简单地打开各个子文件夹，再通过检查 <code>ProfileImagePath</code> 找到正确的那个；
<br>
<img src="https://user-images.githubusercontent.com/2248674/46723321-227e2880-ccaa-11e8-83e4-49add015b05d.png">
</li>
<li title="In the right-pane, double-click the ProfileImagePath value and change the user profile path to your desired name. In my example, I renamed the account folder from C:\Users\Tom to C:\Users\Tom_New.">
在右边的面板中，双击并改变 <code>ProfileImagePath</code> 的值；在本范例中，我们把用户目录路径从 <code>C:\Users\Tom</code> 修改为 <code>C:\Users\Tom_New</code>；
<br>
<img src="https://user-images.githubusercontent.com/2248674/46723549-b18b4080-ccaa-11e8-8089-add2fe09726a.png">
</li>
<li title="Close the Registry Editor window. Logout of the Administrator account and log in with your user account. Everything should work fine – all your apps and files should be intact and your user folder should have been renamed.
">
关闭注册表编辑器，登出管理员账户，重新登入你的用户账户。
</li>
</ol>

## 修改 Powershell 脚本执行策略
```powershell
# 为当前机器设定脚本执行策略
Get-ExecutionPolicy -Scope LocalMachine
Set-ExecutionPolicy RemoteSigned -Scope LocalMachine
Set-ExecutionPolicy Restricted -Scope LocalMachine

# 一劳永逸地为当前用户设定脚本执行策略
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
Get-ExecutionPolicy -Scope CurrentUser

# 临时设定脚本执行策略（命令行窗口关闭后，脚本执行策略自动恢复）
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
Get-ExecutionPolicy -Scope Process
```

## 参考文档
1. [How to Rename User Profile Directory in Windows 10, 8 and 7 | Password Recovery](https://www.top-password.com/blog/rename-user-profile-directory-in-windows/)