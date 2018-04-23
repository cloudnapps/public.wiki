# 云加人脸识别程序安装手册
docker方式运行（推荐），推荐使用ubuntu等linux环境，因为docker的运行效率比mac和win上高。

推荐配置：4核CPU+8G内存的ubuntu环境，可以支持6个摄像头同时工作。

## 安装docker
1. [mac环境](http://www.runoob.com/docker/macos-docker-install.html)
2. [windows环境](http://www.runoob.com/docker/windows-docker-install.html)
3. [Ubuntu环境](http://www.runoob.com/docker/ubuntu-docker-install.html)
4. [CentOS环境](http://www.runoob.com/docker/centos-docker-install.html)

## 获取相关配置文件
https://github.com/cloudnapps/public/issues/1
> config-example.zip
### ubuntu下可运行以下命令(厂商提供config包)
sh -c "$(curl -fsSL http://biz-demo.cloudnapps.com/install-face-recog.sh )" face-recog config0423.tar

## 环境设置
1. 登录 登录命令和密码在配置文件包的readme.txt里

2. 修改win-start.bat里的相关路径（如果使用windows）

3. 全部替换样例配置文件里的IP地址(127.0.0.1)为本机IP地址

4. 修改FaceCamera目录下的settings.py,其中connections.camera.endpoint设置成支持rtsp协议的局域网摄像头  
    >其中connection.camera.endpoint的格式为rtsp://admin:<摄像头访问加密密码>@<摄像头IP地址>:554/h264/ch1/main/av_stream

5. 如有多个摄像头，复制FaceCamera整个目录(如FaceCamera2），并修改camera的_id要求唯一（可以使用摄像头设备ID），areaId要求唯一（并与“云加线下智能感知分析平台”中的相应配置对应）。并且修改win-start.bat或linux-start.sh文件，按照FaceCamera的启动命令格式添加一条新的给FaceCamera2  
    >云加线下智能感知分析平台上的配置可见https://github.com/cloudnapps/public/issues/2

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