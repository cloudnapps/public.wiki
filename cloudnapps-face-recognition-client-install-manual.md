# 云加人脸识别程序安装手册
docker方式运行（推荐），推荐使用ubuntu等linux环境，因为docker的运行效率比mac和win上高。

推荐配置：4核CPU+8G内存的ubuntu环境，可以支持6个摄像头同时工作。

## 安装docker
1. [mac环境](http://www.runoob.com/docker/macos-docker-install.html)
2. [windows环境](http://www.runoob.com/docker/windows-docker-install.html)
3. [Ubuntu环境](http://www.runoob.com/docker/ubuntu-docker-install.html)
4. [CentOS环境](http://www.runoob.com/docker/centos-docker-install.html)

## 获取相关配置文件
docker login --username=luckytedy@sina.com registry.cn-hangzhou.aliyuncs.com
<密码咨询管理员>

docker volume create mongodbdata

docker network create -d bridge face-net

### ubuntu和Mac下可运行以下命令(厂商提供config包)
sh -c "$(curl -fsSL http://biz-demo.cloudnapps.com/install-face-recog.sh )" face-recog config_xxx.tar
<config_xxx.tar咨询管理员>

## 环境设置
1. 登录 登录命令和密码在配置文件包的readme.txt里
    >修改win-start.bat里的相关路径（如果使用windows） 

2. 登录云加线下智能感知分析平台，配置可见https://github.com/cloudnapps/public/issues/2
    >输入每个摄像头ID(可以使用摄像头设备ID)和区域ID(自定义）

    >输入每个摄像头的访问地址：rtsp://admin:<摄像头访问加密密码>@<摄像头内网IP地址>:554/h264/ch1/main/av_stream

## 启动
_首次启动会自动下载docker镜像，请耐心等待_
## Windows
```
win-start.bat
```

## Mac和Ubuntu
```
sh linux-start.sh
```

## 