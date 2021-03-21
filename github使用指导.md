# 目录 #
* [第一阶段](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E7%AC%AC%E4%B8%80%E9%98%B6%E6%AE%B5)
  * [什么是github](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E4%BB%80%E4%B9%88%E6%98%AFgithub)
  * [注册与配置](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E6%B3%A8%E5%86%8C%E4%B8%8E%E9%85%8D%E7%BD%AE)
  * [代码上线](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E4%BB%A3%E7%A0%81%E4%B8%8A%E7%BA%BF)
* [第二阶段](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E7%AC%AC%E4%BA%8C%E9%98%B6%E6%AE%B5)
  * [git常用命令](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#git%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4)
* [第三阶段](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E7%AC%AC%E4%B8%89%E9%98%B6%E6%AE%B5)
  * [生命周期](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E7%AD%89%E6%A6%82%E5%BF%B5)
  * [分支与子项目](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E5%88%86%E6%94%AF%E5%92%8C%E5%AD%90%E9%A1%B9%E7%9B%AE%E7%9B%B8%E5%85%B3%E6%A6%82%E5%BF%B5)
  * [多人协作](https://github.com/ShenXiangLaboratory/ShenXiang_Laboratory/wiki/github%E4%BD%BF%E7%94%A8%E6%8C%87%E5%AF%BC#%E5%A4%9A%E4%BA%BA%E5%8D%8F%E4%BD%9C)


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

# 第二阶段 #
## git常用命令 ##
### 1.git help ###
当你学会了`help`命令时，你就完全具备了学习命令行操作的能力。 但是学习git的关键是理解git如何管理代码。
### 1.5git config ###
`git config`命令用于配置自己的`Git`工作环境。 如，配置全局用户：`git config --global user.name "feng" git config --global user.email feng@example.com`更多操作自己学习。

这里只给些通俗但不专业的提示。
### 2.git pull ###
命令的作用是，取回远程主机某个分支的更新，再与本地的指定分支合并。它的完整格式稍稍有点复杂。

一般都是取回远程主机`master`分支的更新，与本地合并，起到更新本地库的作用。

push 代码之前，使用这个命令更新下本地，才能顺利`push`

事实上，这个命令是`git fetch`与`git merge`的组合。
### 3.git log ###
很重要的命令，可以显示`commit`的历史日志。主要用于版本回滚。
红线上是`commit id`
### 4.git reflog ###
该命令管理在`reflog`中记录的信息。可以查看本地所有`commit`的记录。主要用于版本的滚回。滚回，不是回滚，自己体会。
### 5.git reset ###
更改代码版本到某一次提交的版本，查看历史版本使用上面介绍过的两个命令`git log`and`git reflog`

`git reset commit_id` 其中`commit_id`就是上面两步中的`commit id`
### 6.git tag ###
给代码打一个标签，这个命令的重要性体现在日后工作中。这里作为了解。

大致流程是：写代码，添加并且写commit (add, commit)，然后`git push`（第一次），tag（`git tag` xxxx.xx.x），然后`git push --tags`(第二次push)。
### 7.git status 和 git diff ###
`git status`记录每次更新到仓库，可以查看当前哪些文件被修改。

`git diff`查看尚未暂存的文件更新了哪些部分，可以查看在上个版本的基础上，你所修改的具体内容。
### 8.git fetch 和 git branch ###
`git fetch <远程主机名>`将某个远程主机的更新，全部取回本地。

取回指定更新使用：`git fetch <远程主机名> <分支名>`

取回更新后可以使用`git branch <-r 用来查看远程分支> <-a 查看所有分支>`
### 9.git checkout 和 git merge ###
`git checkout`可以查看当前所在分支。`git checkout [<选项>] <分支> `可以转换到指定分支。（查看所有分支用git branch -a）

在8的基础上，使用`git merge origin/master`合并本地与远程master分支，这种操作的结果等价于`git pull`

在8的基础上，也可以merge到其他分支，比如先使用`git checkout -b newBrach origin/master在origin/master`的基础上，创建一个新分支，然后`git merge newBranch`合并远程与新分支。
# 第三阶段 #
## 生命周期等概念 ##
## 分支和子项目相关概念 ##
## 多人协作 ##
### 如果没有push权限 ###
第一步：在github上点击fork后就能在你的账号下创建一个副本

第二步：对你的副本仓库修改，然后`add commit push`

第三步：`git pull upstream`其中upstream为项目所有者账号下的的仓库clone地址

第四步：在github界面里点击pull request创建一个PR，项目所有者看到PR，确认没问题后就会merge到他的master分支
### 有push权限 ###
那么就不用fork副本了，但是规定需要自己新建一个分支，然后操作分支，最后和上面第四步一样

UI工具推荐：Source tree

更系统的学习可以参考：<br>
[官方文档](https://git-scm.com/book/zh/v2)

[git - 简明指南](http://rogerdudler.github.io/git-guide/index.zh.html)

[廖雪峰的网络日志](https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)