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

### 待续