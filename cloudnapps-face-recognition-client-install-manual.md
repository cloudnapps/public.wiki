# 云加人脸识别程序安装手册
docker方式运行（推荐），推荐使用ubuntu等linux环境，因为docker的运行效率比mac和win上高。

## 安装docker
1. [mac环境](http://www.runoob.com/docker/macos-docker-install.html)
2. [windows环境](http://www.runoob.com/docker/windows-docker-install.html)
3. [Ubuntu环境](http://www.runoob.com/docker/ubuntu-docker-install.html)
4. [CentOS环境](http://www.runoob.com/docker/centos-docker-install.html)

## 获取相关配置文件

## 环境设置
1. 登录 登录命令和密码在配置文件里
2. 修改win-start.bat, linux-start.sh里的相关路径
3. 替换配置文件里的ip地址为本机ip地址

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