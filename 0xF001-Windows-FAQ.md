<h1>如何进入安全模式</h1>
在启动装有 Windows 系统的计算机时，
按下功能键 <kbd>F8</kbd> 进入 Windows 系统高级选项菜单。

## 参考文档
1. [高级启动选项（包括安全模式） - Windows 帮助](https://support.microsoft.com/zh-cn/help/17419/windows-7-advanced-startup-options-safe-mode)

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

## 参考文档
1. [How to Rename User Profile Directory in Windows 10, 8 and 7 | Password Recovery](https://www.top-password.com/blog/rename-user-profile-directory-in-windows/)