集群部署 Vagrant & VirtualBox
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

### 1. Rethinkdb 集群

```
git clone https://github.com/openstf/setup-examples.git
cd setup-examples/db
vagrant up // 等待镜像下载完成
```