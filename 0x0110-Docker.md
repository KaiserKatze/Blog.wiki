Docker 是一种容器。

Linux 容器是一个在单一 Linux 主机上提供多个隔离的 Linux 环境的操作系统级虚拟技术。不像虚拟机（VM），容器并不需要运行专用的访客操作系统。容器们共享宿主机的操作系统内核，并使用访客操作系统的系统库来提供所需的功能。由于不需要专用的操作系统，因此容器要比虚拟器启动快得多。

容器借助 Linux 内核的 Namespaces、Apparmor、SELinux 情景模式、chroot 和 CGroup 等功能来提供类似于虚拟机的隔离环境。Linux 的安全模块可以确保正确地控制容器对宿主机和内核的访问，从而避免各种入侵活动。此外，在宿主机上可以运行不同的 Linux 发行版，只要它们运行在同样的 CPU 架构下。

简单来说，容器提供的是一种基于各种 Linux 发行版创建容器镜像的方法、一套管理容器生命周期的 API、与该 API 交互的客户端工具、保存快照的功能、在宿主机之间迁移容器实例的能力，等等。

更多有关“容器”历史的内容，参阅【[观点|Linux 容器技术史话：从 chroot 到未来](https://linux.cn/article-6975-1.html)】。

# `Dockerfile`

## 格式

> 参看 [Dockerfile Format | Docker Documentation](https://docs.docker.com/engine/reference/builder/#format)。

Dockerfile 由注释（Comment）和指令（Instruction）组成。

注释，是指，它对镜像的生成没有实质作用。
以井号（#）开头的行，除非这一行是合法的[解析器指令](https://docs.docker.com/engine/reference/builder/#parser-directives)（parser directive），否则这一行是注释。
当井号出现在行首以外的位置时，它是作为参数的。

Dockerfile 必须以 `FROM` 指令开始，
用于指明用于构建镜像的[基础镜像](https://docs.docker.com/engine/reference/glossary/#base-image)（Base Image）；
不过 `FROM` 指令前可以存在一个或若干个 `ARG` 指令。

## 参考文档
1. [Dockerfile reference | Docker Documentation](https://docs.docker.com/engine/reference/builder/)
2. [Best practices for writing Dockerfiles | Docker Documentation](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
3. [Use multi-stage builds | Docker Documentation](https://docs.docker.com/develop/develop-images/multistage-build/)
4. [About storage drivers | Docker Documentation](https://docs.docker.com/storage/storagedriver/)

# `docker-compose.yml`

## 参考文档
1. [Overview of Docker Compose | Docker Documentation](https://docs.docker.com/compose/overview/)
2. [Compose file version 3 reference | Docker Documentation](https://docs.docker.com/compose/compose-file/)


# 常用命令

> 以交互模式进入容器后，用户可以先后按下 <kbd>CTRL + P</kbd><kbd>CTRL + Q</kbd> 退出容器而不终止容器进程。

## 登录
```bash
$ docker login -u <User.Name>
Password:
WARNING! Your password will be stored unencrypted in /root/snap/docker/384/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
```

## 登出
```bash
$ docker logout
```

## 构建镜像
```bash
docker build -t <ImageName[:ImageTag]> <URL>
```

## 删除镜像
```bash
docker rmi <ImageName[:ImageTag]>
```

## 标记镜像
执行标记镜像指令会产生一个新镜像，链接源镜像。两者本质上是同一个镜像，仅仅是名称不同而已。
```bash
docker tag <SourceImage[:Tag]> <TargetImage[:Tag]>
```

## 拉取镜像
```bash
docker pull <[User.Name/]ImageName[:ImageTag]>
```
拉取到本地的镜像会被命名为 `<[User.Name/]ImageName[:ImageTag]>`。

## 推送镜像
```bash
docker push <User.Name/ImageName[:ImageTag]>
```

## 查看列举本地镜像
```bash
docker images
```

## 运行镜像
```bash
docker run -d <ImageName[:ImageTag]> [Commands]
docker run -it <ImageName[:ImageTag]>
```

## 移除所有已停止容器
```bash
docker rm $(docker ps -a -q)
```

## 参考文档
1. [docker | Docker Documentation](https://docs.docker.com/engine/reference/commandline/docker/)

# 防火墙设置
参阅【[0x01FF 建立防火墙 · donizyo/donizyo.github.io Wiki](https://github.com/donizyo/donizyo.github.io/wiki/0x01FF-%E5%BB%BA%E7%AB%8B%E9%98%B2%E7%81%AB%E5%A2%99#docker-%E7%9B%B8%E5%85%B3)】

# 参考文档
1. [Docker - Build, Ship, and Run Any App, Anywhere](https://www.docker.com/)
2. [Docker 教程](http://www.runoob.com/docker/docker-tutorial.html)
3. [Docker 和 Kubernetes 入门](https://www.ibm.com/developerworks/cn/cloud/library/cl-getting-started-docker-and-kubernetes/index.html)
4. [使用docker编译部署开源c/c++程序（一） - 简书](https://www.jianshu.com/p/30fa6448bb63)
5. [Digging into Docker layers – Jessica G – Medium](https://medium.com/@jessgreb01/digging-into-docker-layers-c22f948ed612)