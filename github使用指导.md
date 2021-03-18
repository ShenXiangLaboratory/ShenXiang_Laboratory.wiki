# 第一阶段 #
## 什么是github ##
是一个面向开源及私有软件项目的托管平台，因为只支持Git作为唯一的版本库格式进行托管，故名GitHub。 操作时可以选择命令行操作(推荐)，也可以使用web界面和GitHub Desktop。原则上会用git，github就不在话下。
## 注册与配置 ##
* 注册不在叙述[自行解决](https://github.com/)，如果下载过[Github Desktop应用程序](https://desktop.github.com/)可以跳过下面的配置说明
* 配置:
  * 本地创建ssh，`$ ssh-keygen -t rsa -C "uremail@uremail.com"`，邮箱与github上注册的邮箱保持一致。
  * 默认清空下会在~/目录下生成`.ssh`文件夹，进去，打开`id_rsa.pub`，复制里面的key。
  * 在github上，进入 Account Settings（账户配置），选择左边的SSH Keys，Add SSH Key,title无所谓，粘贴刚刚的key。
  * 验证，`$ ssh -T git@github.com`，第一次需输入`yes`，之后就会看到：`You've successfully authenticated, but GitHub does not provide shell access`
## 代码上线 ##
### 1.clone repository ###

使用`git clone https://github.com/syuctacm/syuctacm.git`命令获取最新的代码。如果本地之前以及存在该项目，最简单的方式就在直接把对应的文件目录删除，然后clone下最新的代码。
`clone`代码时会要求输入用户名和密码，直接输入自己的用户名和密码即可。
### 2.修改代码 ###
修改库中相关的代码并保存。
### 3.将修改的代码提交到github ###
可使用`git status`查看自己对哪些代码有修改，防止漏提交代码，特别注意`modified`标记的代码，如果是新增文件，也需要提交。
修改文件之后如果需要上线，需要添加到git的追踪，比如在某个git目录下，有三个文件example1.py、example2.py、example3.py
* 如果你只修改了example1.py这个文件，这种时候就可以用`git add example1.py`来将单个文件添加到git的追踪中
* 如果三个文件（所有文件）你都修改了，可以直接用`git add .`把所有文件添加到git的追踪中 
### 4.git commit ###
将文件添加到git后，需要做`commit`来记录你刚刚做了哪些修改（git帮你），`commit`需要添加简单的说明 （这个你自己写，可以很简单，但是必须有）。 `git commit -m "你需要的说明"`
### 5.git push ### 
做完commit之后，你需要把你做修改上传到github上面，就可以使用`git push`上传代码。

以上内容看完后就理论上就可以入门学习git了。当然还需要理解git的各种概念与相关的命令才行。
