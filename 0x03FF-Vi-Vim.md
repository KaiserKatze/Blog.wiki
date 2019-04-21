# 缩进

```vi
:set autoindent
:set tabstop=2
:set expandtab
:set softtabstop=2
:set shiftwidth=2
```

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