# 下载
你可以选择使用 `svn` 下载：
```bash
# ofbiz-framework trunk
svn co http://svn.apache.org/repos/asf/ofbiz/ofbiz-framework/trunk ofbiz-framework
# ofbiz-plugins trunk
svn co http://svn.apache.org/repos/asf/ofbiz/ofbiz-plugins/trunk plugins
```
也可以选择用 `git` 下载：
```bash
git clone https://github.com/apache/ofbiz-framework
git clone https://github.com/apache/ofbiz-plugins
```

# 安装/运行
安装和运行 OFBiz 都需要使用 `gradlew`。

## 安装 Gradle
如果你没有安装过 Gradle，你可以选择 [手动安装](https://gradle.org/install/#manually)。


## 安装 JDK
Gradle 还进一步依赖 Java 运行时环境，你可以从 [Oracle JDK 8](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html) 和 [OpenJDK 9](http://openjdk.java.net/projects/jdk9/) 中任选一个安装。