集群部署 Vagrant & VirtualBox（OS X）
====

<https://github.com/openstf/setup-examples>  
and  
<https://github.com/openstf/setup-examples/blob/master/docs/coreos_fleet.md>

基础环境
----

+ Vagrant
+ VirtualBox

搭建
----

### 1. 安装/运行 Rethinkdb 集群

```
git clone https://github.com/openstf/setup-examples.git
cd setup-examples/db
vagrant up // 等待镜像下载完成
```

安装结束后，Rethinkdb 服务也启动了，可以访问 <http://198.162.50.11:8080/> 来验证是否运行成功。

Vagrant 的配置文件为 <https://github.com/openstf/setup-examples/blob/master/db/Vagrantfile>

### 2. 安装/运行 CoreOS 集群

1\. 安装 fleet client

```
brew install fleetctl
```

2\. 将 Android 设备通过 USB 连接到 Mac 上，运行 `adb device` 查看是否连接正常；

3\. 运行 `VBoxManage list usbhost` 查看连接的 USB 设备，找到 Android 设备的信息，如下：

```
UUID:               0fc9abd3-f01e-4442-892f-4565f06f4ca4
VendorId:           0x0489 (0489)
ProductId:          0x1ab1 (1AB1)
Revision:           255.255 (255255)
Port:               7
USB version/speed:  0/High
Manufacturer:       Android
Product:            Android
SerialNumber:       L250503HN1K2
Address:            p=0x1ab1;v=0x0489;s=0x000009080af9b5d5;l=0x14700000
Current State:      Available
```

4\. 将 Android 设备的信息填写到 'setup-examples/coreos/Vagrantfile' 中第 52 行之后：

```
          # Add usb filter to attach device
          v.customize ['modifyvm', :id, '--usb', 'on']
          # Run VBoxManage list usbhost command to get vendor_id and product_id of device
          # Uncomment below line and add $VENDOR_ID and $PRODUCT_ID of your device
          # In case of multiple devices, copy and paste below line.

          # v.customize ['usbfilter', 'add', '0', '--target', :id, '--name', $ANY_NAME, '--vendorid', $VENDOR_ID, '--productid', $PRODUCT_ID]
          v.customize ['usbfilter', 'add', '0', '--target', :id, '--name', 'Nokia N1', '--vendorid', '0x0489', '--productid', '0x1ab1']
```

5\. 启动 CoreOS

```
cd setup-examples/coreos
vagrant up // 等待镜像下载完成
```

安装结束后，会有三个 CoreOS 在运行。可以运行 `vagrant global-status` 来查看 vagrant 的运行状况：

```
id       name    provider   state   directory
----------------------------------------------------------------------------
25c438d  default virtualbox running */setup-examples/db
8c72e47  core-01 virtualbox running */setup-examples/coreos
ca497d1  core-02 virtualbox running */setup-examples/coreos
8b229b2  core-03 virtualbox running */setup-examples/coreos
```