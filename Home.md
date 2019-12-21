Welcome to the git_configure wiki!

***

[Windows版本的Git配置点这里](https://github.com/leledeyuan00/git_configure/wiki/Windows)

Ubuntu看下面 👇

***

安装小兔子，小兔子是一个Linux的可视化Git应用程序，可以比较直观的使用Git

`sudo apt-get install rabbitvcs-*`

这个过程可能要等一段时间....先进行下面的操作。

不过如果等太久就更换源吧，换成华为或者清华的。

***

访问服务器，打开浏览器，点击[GitLab](http://219.223.251.59:5050)或者在地址栏中输入 http://219.223.251.59:5050 

点击Register注册账号，该账号是本地账号，只能在局域网中使用

![注册账号](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/Selection_007.png)

username和邮箱可用作登录账号，建议填写可使用的邮箱，以后可能会有邮件推送的功能。

注册成功后，可以看到 Project 和 Group 等信息，这时先配置一下GitLab账号信息。

点击右上角小头像，选择Setting，左侧选则SSH Keys。

可以看到右侧出现一个文本框，这个文本框用于输入本地的SSH秘钥，下面我们来获取一下本地的SSH秘钥。

***
打开终端，输入。其中“”中的 Your Name 替换为Gitlab中注册的Username，邮箱同理。

`git config --global user.name "Your Name"`

`git config --global user.email "email@example.com"`

然后访问 `～/.ssh` 目录，查看其中是否已存在文件，如果已存在，可以先备份后删除。

`cd ~/.ssh`

生成秘钥，引号内替换为注册邮箱。

`ssh-keygen -t rsa -C "youremail@example.com"`

连续按三个回车。（第一个回车是将秘钥生成在默认目录下，第二个回车和第三个回车是生成空密码）

此时`ls`一下`~/.ssh`目录，可以看到两个文件： `id_rsa` 和 `id_rsa.pub`。这两个是成对出现的，我们打开后缀为.pub的文件，这个是公钥。

`sudo gedit id-rsa.pub`

复制所有，至刚刚的GitLab的文本框中，点击添加，`title`会自动生成，如下图。

![添加秘钥](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/Selection_008.png)

这时来SSH一下这个服务器。

`ssh -T git@219.223.251.59`

如果第一次访问，则会出现

```
The authenticity of host 'git@219.223.251.59' can't be established.
ECDSA key fingerprint is SHA256:HbW3g8zUjNSksFbqTiUWPWg2Bq1x8xdGUrliXFzSnUw.
Are you sure you want to continue connecting (yes/no)? 
```
输入`yes`，回车。

`Warning: Permanently added 'git@219.223.251.59' (ECDSA) to the list of known hosts.`

出现如上信息，则链接成功。

***

这时小兔子应该已经安装完成，要重启一下文件系统，打开终端输入

`nautilus -q`

`nautilus`

然后新建一个测试文件夹，右键点击空白处，如果成功，则可以看到右键菜单栏中多了一些内容，这些就是小兔子。

![小兔子](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/picture/Menu_010.png)

点击Git > Clone 在其中输入 `git@219.223.251.59:public_group/test.git` 可用于测试是否成功。

然后大家可以私聊我或者给我发邮件373556662@qq.com，拉大家进入我们的Group中，以后的所有操作都会在Group内完成，包括创建工程、维护代码和编辑wiki。

***

GitLab Tutorial1 -- pull

我创建了一个公用的Group，方便大家进行测试

在`GitLab`主界面左上角选择`Groups`，然后选择`Explore Groups`

![公用Groups](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/picture/Selection_011.png)

选择其中的`public_group`，点击`test`工程

![test工程](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/picture/Selection_012.png)

在工程内的右边，和`Github`中一样，有一个`clone`的蓝色小按钮，然后点击上面SSH的链接

![clone](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/picture/Selection_013.png)

便可以获取该工程的clone链接。回到刚刚新建的文件夹，删掉刚刚测试下载下来的工程，重新使用git -> clone 下载该测试工程～ 

***

Tutorial2 -- push

可以看到文件夹内只有一个`README.md`文件，右下角有一个绿色的小对号，这个对号表示该文件与目前服务器中是一致的。

![绿色小对号](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/picture/Selection_018.png)

接下来双击文件进行修改，任意添加一些信息，然后保存。此时可以看到右下角的绿色小对号变成了红色叹号，这是表示该文件被修改了。

![红色叹号](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/picture/Selection_015.png)

然后右键点击空白处，选择`commit`，中文版本为`提交`。这时会弹出一个对话框，在上方的`Add Messege`中要添加你为什么修改了这个工程（很重要！），然后点击OK。

![提交commit](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/picture/Selection_016.png)

![提交](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/picture/Selection_017.png)

然后在空白处右键，点击`push`进行代码提交。

在文件夹中按F5进行刷新，可以看到右下角的红色叹号又变回了绿色小对号，证明此次上传操作成功！

这时便可以在GitLab中看到刚刚已修改的部分～～

***

Tutorial 3 -- 添加、删除文件

添加文件之后，在commit里要把 `show unvisioned files` 勾掉，便可以看到新添加的文件，然后选择该文件，点击提交；

删除文件需要使用右键，`RabbitVCS Git > Delete`删除才可以，不然commit会以为这个文件是丢失了，而不是被用户删除了，无法判断是否需要更改服务器中的工程文件。

***

这些便是Git的基本操作。

Rabbit还有很多方便的功能，比如右键点击Git中的`Show Log`可以在本地很方便的查看代码历史的版本更替，等等...

GitLab中也有很多有意思的功能，添加Wiki，提交Issue等等，详细可以查看 http://219.223.251.59:5050/help 。

以后我们的Wiki地址为 http://219.223.251.59:5050/jiang/wiki/blob/master/README.md 。界面还是很友好的，大家可以尽情的写wiki啦。

PS：工程内的文件名尽量不要使用中文，使用中文会出现很多奇奇怪怪的问题...

有问题，可以随时联系373556662@qq.com，撒花～
