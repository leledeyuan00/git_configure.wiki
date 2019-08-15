Welcome to the git_configure wiki!

***

安装小兔子，小兔子是一个Linux的可视化Git应用程序，可以比较直观的使用Git

`sudo apt-get install rabbitvcs-*`

这个过程可能要等一段时间....

***

访问服务器，打开浏览器，点击[GitLab](http://219.223.251.59:5050)或者在地址栏中输入 http://219.223.251.59:5050 

点击Register注册账号，该账号是本地账号，只能在局域网中使用

![注册账号](https://raw.githubusercontent.com/leledeyuan00/git_configure/master/Selection_007.png)

username和邮箱可用作登录账号，建议填写可使用的邮箱，以后可能会有右键推送的功能。

注册成功后，可以看到 Project 和 Group 等信息，这时先配置一下GitLab账号信息。

点击右上角小头像，选择Setting，左侧选则SSH Keys

可以看到右侧出现一个文本框，这个文本框用于输入本地的SSH秘钥，下面我们来获取一下本地的SSH秘钥

***
