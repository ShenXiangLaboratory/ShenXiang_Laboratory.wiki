# 第一阶段 #
## 什么是github ##
是一个面向开源及私有软件项目的托管平台，因为只支持Git作为唯一的版本库格式进行托管，故名GitHub。 操作时可以选择命令行操作(推荐)，也可以使用web界面和GitHub Desktop。原则上会用git，github就不在话下。
## 注册与配置 ##
* 注册不在叙述[自行解决](https://github.com/)，如果下载过[Github Desktop应用程序](https://desktop.github.com/)可以跳过下面的配置说明
* 配置:
  * 本地创建ssh，$ ssh-keygen -t rsa -C "uremail@uremail.com"，邮箱与github上注册的邮箱保持一致。
  * 默认清空下会在~/目录下生成.ssh文件夹，进去，打开id_rsa.pub，复制里面的key。
  * 在github上，进入 Account Settings（账户配置），选择左边的SSH Keys，Add SSH Key,title无所谓，粘贴刚刚的key。
  * 验证，$ ssh -T git@github.com，第一次需输入yes，之后就会看到：You've successfully authenticated, but GitHub does not provide shell access
## 代码上线 ##
### 1.clone repository ###

使用`git clone https://github.com/syuctacm/syuctacm.git`命令获取最新的代码。如果本地之前以及存在该项目，最简单的方式就在直接把对应的文件目录删除，然后clone下最新的代码。
`clone`代码时会要求输入用户名和密码，直接输入自己的用户名和密码即可。
