在 Ubuntu 上通过 npm 安装运行 STF
====

[安装依赖](https://github.com/openstf/stf#requirements)
----

**# 请按顺序完成安装，每一项都必须安装 #**

### Node.js

参考 [NodeSource Node.js and io.js Binary Distributions](https://github.com/nodesource/distributions) 安装 Node.js：

```
# 1. 添加源，并更新缓存
curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
# 2. 安装 nodejs
sudo apt-get install -y nodejs
```

### [Proto Buffer](https://github.com/google/protobuf/releases)

```
# 1. 下载 proto-cpp-* 压缩包，并解压缩
# 2. 进入 proto-cpp-*/ 目录，执行
./configure
# 3. 编译
make
# 4. 检查编译是否成功
make check
# 5. 如果编译成功，安装
sudo make install
```

### RethinkDB

参考 [Install RethinkDB on Ubuntu](http://rethinkdb.com/docs/install/ubuntu/) 安装 RethinkDB：

```
# 1. 添加源
source /etc/lsb-release && echo "deb http://download.rethinkdb.com/apt $DISTRIB_CODENAME main" | sudo tee /etc/apt/sources.list.d/rethinkdb.list
# 2. 添加 key
wget -qO- https://download.rethinkdb.com/apt/pubkey.gpg | sudo apt-key add -
# 3. 更新缓存
sudo apt-get update
# 4. 安装 rethinkdb
sudo apt-get install rethinkdb
```

### GraphicsMagick

```
sudo apt-get install graphicsmagick
```

### ZeroMQ

参考 [zeromq.node Wiki: Installation](https://github.com/JustinTulloss/zeromq.node/wiki/Installation) 安装 libzmq-dev

```
# 1. 添加源
sudo add-apt-repository ppa:chris-lea/zeromq
sudo add-apt-repository ppa:chris-lea/libpgm
# 2. 更新缓存
sudo apt-get update
# 3. 安装 libzmq
sudo apt-get install libzmq-dev
```

### yasm

```
sudo apt-get install yasm
```

### pkg-config

```
sudo apt-get install pkg-config
```

### git

```
# 1. 安装 git
sudo apt-get install git
# 2. 配置全局用户名和邮箱
git config --global user.name "Your Name"
git config --global user.email "youremail@domain.com"
```

### build-essential

```
sudo apt-get install build-essential
```

### ADB

```
sudo apt-get install android-tools-adb
```

安装 STF
----

### 1. node-gyp

```
sudo npm install -g node-gyp --registry=https://registry.npm.taobao.org
```

` --registry=https://registry.npm.taobao.org` 部分是通过 npm.taobao.org 的 npm 镜像来加速下载。

可通过 `node-gyp -h` 来验证是否安装成功：

```
node-gyp -h

  Usage: node-gyp <command> [options]

  where <command> is one of:
    - build - Invokes `make` and builds the module
    - clean - Removes any generated build files and the "out" dir
    - configure - Generates a Makefile for the current module
    - rebuild - Runs "clean", "configure" and "build" all at once
    - install - Install node development files for the specified node version.
    - list - Prints a listing of the currently installed node development files
    - remove - Removes the node development files for the specified version

node-gyp@3.2.1  /usr/lib/node_modules/node-gyp
```

参考 [node-gyp rebuild 卡住的解决方案](https://breeswish.org/blog/2014/11/14/node-gyp-rebuild-freeze/) 预先下载 nodejs 的源码：

```
sudo node-gyp install --dist-url https://npm.taobao.org/mirrors/node
```

### stf

```
sudo npm install -g stf --registry=https://registry.npm.taobao.org
```

运行
----

### 将被测设备连接到主机

1. 将被测设备的 开发者选项 打开，启用 USB 调试；
2. 通过 USB 线连接设备到主机，在弹出的对话框中勾选 一律允许，然后点击确定。

### 安装 STFService.apk 到被测设备

可以在这里 [下载 STFService.apk](https://github.com/openstf/stf/tree/master/vendor/STFService)，也可以通过 [STFService.apk 源码](https://github.com/openstf/STFService.apk) 编译。

### 启动被测设备的 STFService 进程

```
adb shell am startservice --user 0 \
    -a jp.co.cyberagent.stf.ACTION_START \
    -n jp.co.cyberagent.stf/.Service
```

### 启动 rethinkdb

```
rethinkdb
```

可以通过浏览器访问 <http://127.0.0.1:8080/> 页面来管理 rethinkdb。

### 启动 stf

```
stf local
```

通过浏览器访问 <http://localhost:7100/> 打开 STF 的管理页面，输入任意的用户名和邮箱进入。

参考 Settings -> Keys 页面的帮助文档，添加 adb key。

可以在启动时加入 `--public-ip` 参数，使网络中的其他人可以通过该 IP 访问 STF：

```
stf local --public-ip 12.34.56.78
```

访问 <http://12.34.56.78:7100/> 即可。

DONE :laughing: 