# docker环境搭建
- centos下安装（centos 7版本）
```
# yum install docker

```
## 启动服务
```
# service docker start
```
## 配置docker服务随系统启动
```
# chkconfig docker on

```

## 基本命令

命令 | 作用 | 示例 | 说明
---|---|---| ---
docker run | 运行镜像，如果镜像不存在，则从仓库中获取 | docker run hello-world| -t 选项让Docker分配一个伪终端（pseudo-tty）并绑定到容器的标准输入上， -i 则让容器的标准输入保持打开
docker start | 启动一个已停止的容器 |  docker start c56f29f99448 | c56f29f99448 为容器id，可以通过docker ps -a查看
docker stop | 停止正在运行的容器 | docker stop hello_world
docker pull| 从仓库中下载镜像 | docker pull centos:7 | centos 为镜像名称，7为标签，使用":"隔开
docker push| 将本地镜像上传到仓库中 | docker push taoge/testdocker:v1|
docker imgages | 列出本地已经下载的镜像 | docker imgages |
docker commit | 提交修改后的镜像 | docker commit -m "test" -a "taoge" 0b2616b0e5a8 taoge/test:v2 
docker ps | 列出当前正在运行的容器 | docker ps | 加上-a参数可列出所有镜像，包括已停止的镜像 
docker build | 根据 Dockerfile 创建容器|docker build -t="taoge/test:v2" .|
docker save | 导出镜像到本地文件 | docker save -o centos.7.tar centos:7
docker load | 从导出的本地文件中再导入到本地镜像库 | docker load < centos.7.tar
docker rm | 删除容器 | docker rm | docker rmi hello-world
docker rmi | 删除本地镜像 | docker rmi hello-world | 删除镜像需要先删除正在使用镜像的容器，或者加-f标签强制删除

## 基本概念

### 容器
   
### 镜像

### 仓库
