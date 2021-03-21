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
## 表 ##
表仅在文档页面中可用。

用`|`分隔列创建表。 每列中的第二行必须至少有三个`-`。
<pre>
Header | Header
------ | ------
Cell   | Cell  </pre>
| Header | Header |
|   ---  |   ---  |
|  Cell  |  Cell  |

斜体，粗体和链接在表单元格中是合法的。 开头和结尾的`|`是可选的。
# 结束行 #
用两个空格结束一行，相当于`<br\>`

wiki中用`<br>`来强制换行，或者使用空一行的方法来结束一行
# 字体 #
<pre>*This is italicized*, and so is _this_.
**This is bold**, and so is __this__.
Use ***italics and bold together*** if you ___have to___.</pre>
*This is italicized*, and so is _this_.

**This is bold**, and so is __this__.

Use ***italics and bold together*** if you ___have to___.

您还可以选择文本，然后按`CTRL + I`或`CTRL + B`分别切换斜体或粗体。

你可以使用`<strike>删除线</strike>或<u>下划线</u>`。
## 连接 ##
### 基础连接 ###
有三种写链接的方式。 每个都比上一个更容易阅读：
<pre>Here's an inline link to [Google](http://www.google.com/).
Here's a reference-style link to [Google][1].
Here's a very readable link to [Yahoo!][yahoo].

  [1]: http://www.google.com/
  [yahoo]: http://www.yahoo.com/</pre>
您还可以选择文本，然后按`CTRL + L`使其成为链接，或按`CTRL + L`，而不选择任何文本，以便在当前位置插入链接。

链接定义可以出现在文档的任何位置`-`在使用它们的位置之前或之后。 链接定义名称`[1]`和`[yahoo]`可以是任何唯一的字符串，不区分大小写; `[yahoo]`与`[YAHOO]`相同。