# LaTeX

强烈建议阅读：
1. [Learn LaTeX in 30 minutes - Overleaf, Online LaTeX Editor](https://www.overleaf.com/learn/latex/Learn_LaTeX_in_30_minutes)
2. [LaTeX - Wikibooks, open books for an open world](https://en.wikibooks.org/wiki/LaTeX)
3. [Formatting Information: An introduction to typesetting with LATEX](http://latex.silmaril.ie/formattinginformation/index.html)

## 文档结构
首先你需要了解，凡是 LaTeX 都有一定的文档结构。
最简单的 LaTeX 文档结构如下所示：
```tex
\documentclass{article}

\begin{document}
\end{document}
```

接下来让我们逐条解析这些 LaTeX 指令的涵义。

## 特殊字符
以下字符在 LaTeX 中有特殊含义，想要正常输入它们的话，必须使用转义字符：
<table>
<tr><td>To get</td><td>You must use</td></tr>
<tr><td>#</td><td>\#</td></tr>
<tr><td>$</td><td>\$</td></tr>
<tr><td>%</td><td>\%</td></tr>
<tr><td>&</td><td>\&</td></tr>
<tr><td>\</td><td>\textbackslash{}</td></tr>
<tr><td>^</td><td>\textasciicircum{}</td></tr>
<tr><td>_</td><td>\_</td></tr>
<tr><td>{</td><td>\{</td></tr>
<tr><td>}</td><td>\}</td></tr>
<tr><td>~</td><td>\textasciitilde{}</td></tr>
</table>

### 参考文档
1. [How to escape LaTeX special characters](http://www.cespedes.org/blog/85/how-to-escape-latex-special-characters)
2. [symbols - Escape character in LaTeX - TeX - LaTeX Stack Exchange](https://tex.stackexchange.com/questions/34580/escape-character-in-latex)