在 Ubuntu 14.04 LTS 中通过 Docker 运行 STF
====

环境
----

```
系统：Linux Mint 17.3 Cinnamon 64-bit
内核：3.19.0-generic
```

兼容 Ubuntu 14.04 LTS

安装
----

### 安装 Docker

[Docker](https://docs.docker.com/engine/installation/ubuntulinux/)

### 通过 Docker 下载 openstf/stf 和 rethinkdb 镜像

`sudo docker pull openstf/stf`

`sudo docker pull rethinkdb`

### 运行 rethinkdb 服务

启动 Docker 镜像 `sudo docker run -i -t rethinkdb /bin/bash`

启动后，运行 `rethinkdb --bind all`，会提示服务运行的 IP 及端口，如

>Listening for intracluster connections on port 29015  
Listening for client driver connections on port **28015**  
Listening for administrative HTTP connections on port 8080  
Listening on addresses: 127.0.0.1, **172.17.0.2**, ::1, fe80::42:acff:fe11:2%6  
Server ready, "3a327c77255f_lwh" 32f5463a-480e-43d5-b5c4-54b9a4ecd59b

可通过浏览器访问 172.17.0.2:8080 来查看 rethinkdb 的 Web 管理工具。

### 运行 stf 服务

启动 Docker 镜像 `sudo docker run -i -t openstf/stf /bin/bash`

启动 stf 服务，并指定服务 IP：`RETHINKDB_PORT_28015_TCP=tcp://172.17.0.2:28015 stf local --public-ip 172.17.0.3`

>INF/app 376 [\*] Using pre-built resources  
INF/app 376 [\*] Listening on port **7105**

通过上面指定的 IP，和服务所在端口 172.17.0.3:7105 即可访问 STF 的 Web 页面。

### 安装 ADB

从 [Installing the Android SDK](http://developer.android.com/sdk/installing/index.html) 下载 Android Studio/android sdk，安装（或解压缩），运行并下载 sdk 中的 platform-tools，其中就包含了 adb。

将 sdk/platform-tools/ 目录添加到系统变量中，使 adb 可以在任意位置访问到。

### 连接 Android 设备

打开开发者选项中的 [Android 调试] 功能，通过 USB 线或 [Google search: adb wifi](https://www.google.com/#newwindow=1&q=adb%20wifi) 的方式连接设备。连接成功后，可以执行 `adb devices` 来查看设备是否已连接：

>adb devices  
List of devices attached  
12.34.56.*:5555	device

### 待续