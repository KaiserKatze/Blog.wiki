Apache OFBiz 是一个重量级电子商务网站框架。
它几乎实现了所有的 Java EE 特性，
以 [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) 许可发行。

# 下载 Apache OFBiz
下载 OFBiz 的方法有很多，包括使用 `svn` 下载；我在此选择使用 `git` 下载 Apache OFBiz。

```bash
git clone https://github.com/apache/ofbiz-framework.git
```

# 初始化
使用 `cmd` 切入 `ofbiz-framework` 文件夹，


### 解决办法
首次运行 `gradlew.bat` 后，
Apache OFBiz 会在文件夹 `C:\Users\<YourUserName>\.gradle\wrapper\dists\gradle-3.2.1-bin\` 下
生成一个有着随机名称的文件夹；
在这里面，你应该能看见两个文件：
`gradle-3.2.1-bin.zip.lck` 和 `gradle-3.2.1-bin.zip.part`


