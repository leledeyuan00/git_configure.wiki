Windows下的Git配置

***

**首先在GitLab中注册账号，与Linux中的一样，我就直接复制来了~**

访问服务器，打开浏览器，点击[GitLab](http://219.223.251.59:5050)或者在地址栏中输入 http://219.223.251.59:5050 

点击Register注册账号，该账号是本地账号，只能在局域网中使用

![注册账号](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/Selection_007.png)

username和邮箱可用作登录账号，建议填写可使用的邮箱，以后可能会有邮件推送的功能。

注册成功后，可以看到 Project 和 Group 等信息，这时先配置一下GitLab账号信息。

点击右上角小头像，选择Setting，左侧选则SSH Keys。

可以看到右侧出现一个文本框，这个文本框用于输入本地的SSH秘钥，这时先放着这个页面不用管。

我们来获取一下本地的SSH秘钥。

***

**下载Git_windows**

因为默认Windows不下载Git，要下载一个[GitWindows](https://gitforwindows.org/)的客户端。

https://gitforwindows.org/

一路默认安装.......

成功之后，建立一个测试文件夹，右键点击文件夹内空白处，可以看到出现了"Git GUI Here"与"Git Bash Here"

![右键](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816173758.png)

选择`Git Bash Here`会打开一个命令终端

在终端内配置SSH，其中双引号内替换为在GitLab中注册的用户名和邮箱

`git config --global user.name "Your Name"`

`git config --global user.email "example@email.com"`

生成密钥，双引号内邮箱替换

`ssh-keygen -t rsa -C "example@email.com"`

连续三个回车（第一个回车是将密钥生成至默认的文件夹内，第二个和第三个回车是不创建密码）成功可以看到

![生成密钥](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816174416.png)

红圈内即是默认生成的路径，可从该路径内看到生成的密钥。(路径中的Users即是Windows的当前用户名)

找到保存秘钥的文件夹，打开后缀为`.pub`的文件（可以通过txt文本文档打开），复制所有添加至刚刚的SSH key处添加即可，（title为自动生成）。

![添加秘钥](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/Selection_008.png)

***

**Git测试**

在测试文件夹内点击右键，选择`Git GUI Here`

选择`Clone Existing Repository`

![clone](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816180259.png)

在第一行输入

 `git@219.223.251.59:public_group/test.git`

第二行选择当前的新建的文件夹路径，这里的Git_GUI还需要手动在尾部加一个文件夹作为工程文件夹。

例如：`(Your Directory Path)D:/test`+`/test`

![](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816180331.png)

点击clone之后，首次连接应该会出现

```
The authenticity of host 'git@219.223.251.59' can't be established.
ECDSA key fingerprint is SHA256:HbW3g8zUjNSksFbqTiUWPWg2Bq1x8xdGUrliXFzSnUw.
Are you sure you want to continue connecting (yes/no)? 
```
这样的信息，输入yes，回车等待即可。成功会看到文件夹内出现了一个新的test文件夹，打开会发现一个`README.md`的文件，证明Git成功~

***

**安装小乌龟**

[下载小乌龟](https://tortoisegit.org/download/)按照系统位数来，语言包看心情~

https://tortoisegit.org/download/

下载之后安装，一路默认即可....

安装成功之后会自动弹出一个配置界面

前面几步只要注意**Git的路径**是否正确，**用户名邮箱**等信息是否一致即可。

最后要配置小乌龟使用的密钥，这一步比较麻烦

选择`Generate PuTTY key pair`

![Generate](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816180626.png)

在新弹出的窗口**上方标签栏**选择`Conversions`导入密钥`Import Key`

找到刚刚生成的密钥路径，选择没有后缀`id_rsa`私钥

然后点击`save public key`

保存小乌龟的公钥也至.ssh文件夹，命名为`id_rsa_tor`

![保存公钥](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816180831.png)

再保存私钥，命名为`id_rsa_tor.ppk`

![保存私钥](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816180902.png)


![私钥](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816180930.png)


保存完就可以关闭完成设置了~~

***

**初次使用**

在测试文件夹内，把刚刚clone下来的删掉，重新右键电机空白处就可以看到多了几个小乌龟，选择clone

![小乌龟](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816181019.png)

在`Load Putty Key`中选择刚刚保存的小乌龟的公钥`id_rsa_tor.ppk`

![公钥](https://github.com/leledeyuan00/git_configure/blob/master/windows/微信截图_20190816181105.png)

上面的URL与Git Gui相同，Directory这里会自动生成~ 

clone一下

第一次会弹出个**Warning**出来，询问是否信任这个主机，选是就可以啦。

然后就可以成功clone啦。

***

Pull 和 Push 的方式和Ubuntu中的小兔子大致是相同的。

小乌龟的Push是和Commit在一起一键完成的，右键空白处选择`commit&push`

在填写完Commit信息后，在下面的commit按钮右边的小箭头拉开，选择`commit&push`就可以同时评论和递交代码了。

其他可以参考Ubuntu的Tutorial，在主页面的最下方~

[Ubuntu 小兔子配置](https://github.com/leledeyuan00/git_configure/wiki)