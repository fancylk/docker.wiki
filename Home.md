# docker环境搭建
- centos下安装（centos 7版本）
```
# yum install docker

```
- 启动服务
```
# service docker start
```
- 配置docker服务随系统启动
```
# chkconfig docker on

```

- 常用命令

命令 | 作用 | 示例
---|---|---
docker run | 运行镜像，如果镜像不存在，则从仓库中获取 | docker run hello-world
docker pull| 从仓库中下载镜像 | docker pull centos:7
docker push| 将本地镜像上传到仓库中 | docker push taoge/testdocker:v1
docker imgages | 列出本地已经下载的镜像 | docker imgages 
docker commit | 提交修改后的镜像 | docker commit -m "test" -a "taoge" 0b2616b0e5a8 taoge/test:v2 
docker ps | 列出当前正在运行的容器 | docker ps
docker build | 根据 Dockerfile 创建容器|docker build -t="taoge/test:v2" .
docker save | 导出镜像到本地文件 | docker save -o centos.7.tar centos:7