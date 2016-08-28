# docker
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

## 架构

docker采用C/S的架构，客户端和服务器端可运行在相同的机器上，也可运行在不同的机器上，服务器端以守护进程的方式运行，接受客户端发来的指令对容器、镜像执行各种操作。

## 基本概念

### 容器
容器是从镜像创建的运行实例。它可以被启动、开始、停止、删除。每个容器都是相互隔离的、保证安全的平台。可以把容器看做是一个简易版的 Linux 环境（包括root用户权限、进程空间、用户空间和网络空间等）和运行在其中的应用程序。
### 镜像
Docker 镜像就是一个只读的模板。
镜像可以用来创建 Docker 容器。
例如：一个镜像可以包含一个完整的 ubuntu 操作系统环境，里面仅安装了 Apache 或用户需要的其它应用程序。
Docker 提供了一个很简单的机制来创建镜像或者更新现有的镜像，用户甚至可以直接从其他人那里下载一个已经做好的镜像来直接使用。
### 仓库
仓库是集中存放镜像文件的场所。有时候会把仓库和仓库注册服务器（Registry）混为一谈，并不严格区分。实际上，仓库注册服务器上往往存放着多个仓库，每个仓库中又包含了多个镜像，每个镜像有不同的标签（tag）。

仓库分为公开仓库（Public）和私有仓库（Private）两种形式。

最大的公开仓库是 Docker Hub，存放了数量庞大的镜像供用户下载。 国内的公开仓库包括 Docker Pool 等，可以提供大陆用户更稳定快速的访问。

当然，用户也可以在本地网络内创建一个私有仓库。

当用户创建了自己的镜像之后就可以使用 push 命令将它上传到公有或者私有仓库，这样下次在另外一台机器上使用这个镜像时候，只需要从仓库上 pull 下来就可以了。

## DockerFile

DockerFile由一行行命令语句构成，支持以#开头的注释行。用于构建镜像。一般由基础镜像信息、维护者信息、镜像操作指令、容器启动时执行命令四部分构成。

示例
```
#注释行，由#号开头的都是注释行

# 基础镜像信息，必须是第一行，描述当前镜像基于什么基础镜像构建。
FROM ubuntu

# 描述镜像维护者信息
MAINTAINER docker_user docker_user@email.com

#格式为 ENV <key> <value>。 指定一个环境变量，会被后续 RUN 指令使用，并在容器运行时保持。
ENV PG_MAJOR 9.3

# 更新镜像使用的命令，在基础镜像中可执行的任意多命令。安装软件，修改配置等等。每条 RUN 指令将在当前镜像基础上执行指定命令，并提交为新的镜像。当命令较长时可以使用 \ 来换行。
RUN echo "deb http://archive.ubuntu.com/ubuntu/ raring main universe" >> /etc/apt/sources.list
RUN apt-get update && apt-get install -y nginx
RUN echo "\ndaemon off;" >> /etc/nginx/nginx.conf
# 对外开放的端口格式为 EXPOSE <port> [<port>...]。告诉 Docker 服务端容器暴露的端口号，供互联系统使用。在启动容器时需要通过 -P，Docker 主机会自动分配一个端口转发到指定的端口。
EXPOSE 5900
# 指定启动容器时执行的命令，每个 Dockerfile 只能有一条 CMD 命令。如果指定了多条命令，只有最后一条会被执行。支持三种格式

#CMD ["executable","param1","param2"] 使用 exec 执行，推荐方式；
#CMD command param1 param2 在 /bin/sh 中执行，提供给需要交互的应用；
#CMD ["param1","param2"] 提供给 ENTRYPOINT 的默认参数；
CMD /usr/sbin/nginx

```
## 创建镜像

```
docker build -t myrepo/myapp /tmp/test1/
```

