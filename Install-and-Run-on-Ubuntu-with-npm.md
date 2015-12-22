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

### 待续