# 配置文件

<table>
<tr><td>全局配置文件</td><td>/usr/share/vim/vimrc -> /etc/vim/vimrc</td></tr>
<tr><td>用户配置文件</td><td>~/.vimrc</td></tr>
</table>

# 缩进

```vimrc
:set autoindent
:set tabstop=2
:set expandtab
:set softtabstop=2
:set shiftwidth=2
```

## 行号

```vimrc
:set number
```

## 参考文档

1. [Vim代码缩进设置](http://linux-wiki.cn/wiki/zh-hans/Vim%E4%BB%A3%E7%A0%81%E7%BC%A9%E8%BF%9B%E8%AE%BE%E7%BD%AE)

# 十六进制阅读模式

打开文件以后，输入以下指令即可：

```vi
:%!xxd
```

# 查看/修改文件格式
```vi
# 查看文件格式
:set ff
# 修改文件格式为DOS（Windows）
:set ff=dos
# 修改文件格式为UNIX（LINUX）
:set ff=unix
```

# 删除 [BOM（Byte order mark）](https://en.wikipedia.org/wiki/Byte_order_mark)
```vi
:set nobomb
```

# 参考文档

1. [vim tips and tricks](https://www.cs.oberlin.edu/~kuperman/help/vim/home.html)
2. [VIM 文件编码识别与乱码处理](http://edyfox.codecarver.org/html/vim_fileencodings_detection.html)