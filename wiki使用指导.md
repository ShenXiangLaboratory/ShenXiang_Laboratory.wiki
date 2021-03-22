# 目录 #
* [内部链接](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/wiki%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E5%86%85%E9%83%A8%E9%93%BE%E6%8E%A5)
  * [代码片](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/wiki%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E4%BB%A3%E7%A0%81%E7%89%87)
  * [表格](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/wiki%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E8%A1%A8)
* [结束行](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/wiki%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E7%BB%93%E6%9D%9F%E8%A1%8C)
* [字体与线](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/wiki%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E5%AD%97%E4%BD%93)
* [外部连接](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/wiki%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E8%BF%9E%E6%8E%A5)
  * [基础连接](#基础连接)
  * [高级连接](#高级连接)
* [裸网址](#裸网址)
* [标题头](#标题头)
* [分隔行](#分隔行)
* [列表](#列表)
  * [简单列表](#简单列表)
  * [高级列表：嵌套](#高级列表：嵌套)
* [引用](#引用)
  * [简单引用块](#简单引用块)
  * [高级引用块](#高级引用块)
* [图片](#图片)
* [内联HTML](#内联HTML)
* [Need More Detail?](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/wiki%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#need-more-detail)
  * [表情](#表情)
  * [diff语法](#diff语法)

***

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

### 高级连接 ###
链接可以有一个标题属性，它将显示在悬停上。 标题属性也可以添加; 如果链接本身不足以告诉用户他们要去哪里，这是很有用的。
<pre>
Here's a <span class="hi">[poorly-named link](http://www.google.com/ "Google")</span>.
Never write "[click here][^2]".
Visit [us][web].
  [^2]: http://www.w3.org/QA/Tips/noClickHere
        (Advice against the phrase "click here")
  [web]: https://stackoverflow.com/ "Stack Overflow"</pre>
您还可以使用标准的HTML超链接语法。

`<a href="http://example.com" title="example">example</a> `
## 裸网址 ##
我们修改了我们的Markdown解析器来支持“裸”网址（在大多数但并非所有情况下 - 请注意您网址中的异常字符）; 他们将自动转换为链接：
` I often visit http://example.com. `
通过将URL包围在尖括号中来强制URL：

`I often visit <http://example.com>?`
网址可以是相对的或完整的。
## 标题头 ##
下划线文字，使两个`<h1> <h2>`顶层标题：
<pre>
Header 1
========
Header 2
--------
</pre>
您还可以选择文本，然后按`CTRL + H`来浏览不同的标题样式。

`=`或`-`符号的数量无关紧要; 一个会奏效 但是使用足够的内容可以使文本更简洁。

使用哈希标记：
<pre>
# Header 1 #
## Header 2 ##
### Header 3 ###
</pre>
结尾的`#`号是可选的
## 行规则 ##
通过在行上放置三个或多个连字符，星号或下划线，插入一个行`<hr/>`：
<pre>
Rule #1
---
Rule #2
*******
Rule #3
___
</pre>
符号之间有空格也合法
<pre>
Rule #4   
- - - -
</pre>
你也可以按`CTRL+R`来插入一行.
## 列表 ##
### 简单列表 ###
一个项目符号`<ul>`列表：
<pre>
- Use a minus sign for a bullet
+ Or plus sign
* Or an asterisk
</pre>
一个编号`<ol>`列表：
<pre>
1. Numbered lists are easy
2. Markdown keeps track of the numbers for you
7. So this will be item 3.
</pre>
您还可以选择文本，然后按`CTRL + U`或`CTRL + O`分别切换项目符号或编号列表。

双排列表：
<pre>
- This list gets wrapped in <p> tags
 
- So there will be extra space between items
</pre>
复选框列表
- [x] 需求列表
- [x] 系统设计
- [x] 详细设计
- [ ] 编码
- [ ] 测试
- [ ] 交付
### 高级列表：嵌套 ###
将其他Markdown块放在列表中; 只需为每个嵌套级别缩进四个空格：

<pre>
1. Lists in a list item:
    - Indented four spaces.
        * indented eight spaces.
    - Four spaces again.
2.  Multiple paragraphs in a list items:
    It's best to indent the paragraphs four spaces
    You can get away with three, but it can get
    confusing when you nest other things.
    Stick to four.
 
    We indented the first line an extra space to align
    it with these paragraphs. In real use, we might do
    that to the entire list so that all items line up.
 
    This paragraph is still part of the list item, but it looks messy to humans. So it's a good idea to wrap your nested paragraphs manually, as we did with the first two.
 
3. Blockquotes in a list item:
 
    > Skip a line and
    > indent the >'s four spaces.
 
4. Preformatted text in a list item:
 
        Skip a line and indent eight spaces.
        That's four spaces for the list
        and four to trigger the code block.
</pre>
## 引用 ##
### 简单引用块 ###
在任何行的开头添加一个`>`来创建一个引用块。
<pre>
> The syntax is based on the way email programs
> usually do quotations. You don't need to hard-wrap
> the paragraphs in your blockquotes, but it looks much nicer if you do.  Depends how lazy you feel.
</pre>
或者按`CTRL+Q`
### 高级引用块 ###
要将其他Markdown块放在引用中，只需添加一个>后跟一个空格：
<pre>
> The > on the blank lines is optional.
> Include it or don't; Markdown doesn't care.
> 
> But your plain text looks better to
> humans if you include the extra `>`
> between paragraphs.</pre>
引用里引用
<pre>
> A standard blockquote is indented
> > A nested blockquote is indented more
> > > > You can nest to any depth.</pre>
引用列表
<pre>
> - A list in a blockquote
> - With a &gt; and space in front of it
>    * A sublist
</pre>
在引用中预格式化的文本：
<pre>
>     Indent five spaces total.  The first
>     one is part of the blockquote designator.
</pre>
## 图片 ##
和链接很像，但是在他们面前有一个惊叹号：

`![Valid XHTML](http://w3.org/Icons/valid-xhtml10). `

也可以按`CTRL+G`

方括号中的单词是替代文本，如果浏览器无法显示图像，则会显示该文本。 确保为屏幕阅读软件包含有意义的替代文本。

像链接一样，图像使用参考语法和标题：
<pre>
This page is ![valid XHTML][checkmark].
 
[checkmark]: http://w3.org/Icons/valid-xhtml10
             "What are you smiling at?"
</pre>
注意：Markdown当前不支持图像的最短参考语法：

`Here's a broken ![checkmark].`

但是您可以使用稍微更详细的隐式参考名称：

`This ![checkmark][] works.`

引用名称也用作替代文本。

您还可以使用标准的HTML图像语法，这允许您缩放图像的宽度和高度。

`<img src="http://example.com/sample.png" width="100" height="100">`

地址可以是相对的或完整的。
## 内联HTML ##
不常用就不多写了，有点前端基础就明白了，有兴趣可以看这个连接。 [HTML](https://stackoverflow.com/editing-help#html)
## Need More Detail? ##
查看[official Markdown syntax reference page.](https://daringfireball.net/projects/markdown/syntax)
### 表情 ###
去官网查看表情对应的符号码：http://www.emoji-cheat-sheet.com

### diff语法 ###
```diff
+ 白毛浮绿水
- 红掌拨清波
```
