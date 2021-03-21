# 内部链接 #
主要用于创建目录，和重定向文章

<pre>- [GitHub](#Github)
    - [第一章目录](#第一章)
      - [第二节目录](#第二节)
      - [第三节目录](#第三节)</pre>

也可以使用连接`[[Gihub|Github]]`来重定向其他文档

当名称与链接目标相同时可简写为：`[[github|]]`

当名称与链接目标不同时：`[[github|git]]`

自动隐藏圆括号：`[[什么是github (yeah)|]]`

自动隐藏名字空间：`[[github中文:帮助|]]`
# 代码和预格式文本 #
缩进四个空格以创建转义的`<pre> <code>`块：

(pre 元素可定义预格式化的文本。被包围在 pre 元素中的文本通常会保留空格和换行符。而文本也会呈现为等宽字体。`<pre>`标签的一个常见应用就是用来表示计算机的源代码。`<code> `标签用于表示计算机源代码或者其他机器可以阅读的文本内容。)

<pre>printf("%d\n", 42);  /* what was the

question again? */</pre>
还可以选择文本，然后按`CTRL + K`以代码切换缩进。

文本将被包装在标签中，并以等宽字体显示。 前四个空格将被删除，但所有其他空格将被保留。

标记和HTML在代码块中被忽略：
<pre>You would hate this if it weren't
wrapped in a code block.</pre>

## 代码片 ##
使用反引号创建一个内联代码块`The ``$`` character is just a shortcut for ``window.jQuery``.` （大多数键盘的左上角都是反向键）

像代码块一样，代码片将以等宽字体显示。 Markdown和HTML在其中不起作用。 请注意，与代码块不同，代码跨度要求您手动去除里面所有的HTML语句！

如果您的代码本身包含反引号，则可能需要使用多个反引号作为分隔符： `The name ``Tuple``2`` is a valid .NET type name.`
