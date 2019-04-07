https://blog.csdn.net/wangtaoking1/article/details/78005038
Node.js 是一个基于 Chrome V8 引擎的 JavaScript 运行环境，其使用了一个事件驱动、非阻塞式 I/O 的模型，使其轻量又高效。
Node.js 的包管理器 npm，是全球最大的开源库生态系统，功能及其强大。
这篇文章介绍如何在ubuntu环境下安装node环境。

我使用的系统是ubuntu 16.04，不过在其他版本的系统中应该也适用。

安装python-software-properties
首先需要安装依赖包python-software-properties。

$ sudo apt-get install python-software-properties
1
添加PPA
网站deb.nodesource.com维护了nodejs的各版本安装包的PPA，我们可以从该网站上下载执行导入。

$ curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
1
如果提示没有安装curl，需要先安装curl。
当前6.x版本为比较稳定的版本，我们可以根据自己的需要选择安装不同的版本。

安装nodejs和npm
接下来安装nodejs，安装完成之后npm也自动安装好了。

$ sudo apt-get install nodejs
1
安装完成之后我们查看一下nodejs和npm的版本。

$ node -v
v8.5.0
$ npm -v
v5.3.0
1
2
3
4
配置npm仓库
因为国内的网络环境，直接从npm官方源安装软件包速度会比较慢，甚至导致安装不成功。
我们可以安装nrm工具，用于管理软件源。

$ sudo npm install -g nrm
1
安装完成之后，列出可用的软件源

$ nrm ls
* npm ---- https://registry.npmjs.org/
  cnpm --- http://r.cnpmjs.org/
  taobao - https://registry.npm.taobao.org/
  nj ----- https://registry.nodejitsu.com/
  rednpm - http://registry.mirror.cqupt.edu.cn/
  npmMirror  https://skimdb.npmjs.com/registry/
  edunpm - http://registry.enpmjs.org/
1
2
3
4
5
6
7
8
在国内，我们可以使用taobao的源，速度还相对不错。

$ nrm use taobao
                        
Registry has been set to: https://registry.npm.taobao.org/
1
2
3
配置代理
另外，如果在特定网络环境下需要配置代理的话，可以使用如下命令配置。

$ npm config set proxy http://127.0.0.1:3128
$ npm config set http-proxy http://127.0.0.1:3128
$ npm config set https-proxy https://127.0.0.1:3128
1
2
3
配置代理的方法在windows环境下也是适用的。


刚开始接触nodejs的开发者, 会遇到一个很头疼的问题, nodejs程序很容易崩溃, 这个原因大部分是程序的异常没有进行捕获处理, 但是我们有时候不能提前识别所有异常. 对于j2ee来讲, 就算我们程序异常了, 绝大部分情况是不会让tomcat崩溃的, 那么nodejs这个问题怎么解决了. 一般情况会使用supervisor或pm2来管理, 这里介绍另一种, 通过系统的systemd来启动nodejs程序

systemd 存在于centos7, ubuntu15.04以上的版本, 所以如果大家的系统版本比较低, 就不能使用这种方式

1. 创建配置文件
cd /etc/systemd/system
vi myproject.service
#########################################
[Unit]
Description=node simple server

[Service]
ExecStart=/usr/bin/node /mnt/node_src/myproject/index.js
Restart=always
User=nobody
Group=nobody
Environment=PATH=/usr/bin:/usr/local/bin
Environment=NODE_ENV=production
WorkingDirectory=/mnt/node_src/myproject/

[Install]
WantedBy=multi-user.target
#########################################


ExecStart: 指定执行命令的路径及项目的文件
Restart: 是否重启, 从而保证挂了可以自动启动
User/Group: 执行的用户和用户组, 也可以使用数字标记
Environment: 环境变量
WorkingDirectory: 工作目录

2. 保存配置并启动
# 重载配置文件
sudo systemctl daemon-reload
# 启动服务
sudo systemctl start myproject
# 查看服务状态
systemctl status myproject

3. 如果想设为开机启动
sudo systemctl enable myproject

作者：殷临风
链接：https://www.jianshu.com/p/e59ed9c8dbf3
来源：简书
简书著作权归作者所有，任何形式的转载都请联系作者获得授权并注明出处。