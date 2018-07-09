- [ ] Step1 官方包安装 docker(推荐)
```
wget "https://download.docker.com/linux/ubuntu/dists/xenial/pool/stable/amd64/docker-ce_18.03.1~ce-0~ubuntu_amd64.deb"
或者厂商镜像
wget "http://biz-demo.cloudnapps.com/docker-ce_18.03.0_ce-0_ubuntu_amd64.deb"

sudo dpkg -i docker-ce_18.03.0_ce-0_ubuntu_amd64.deb
```

- [ ] Step1 官方安装 docker
```
sudo apt-get update
sudo apt-get install openssh-server
sudo apt-get install apt-transport-https 　 ca-certificates 　 curl 　 software-properties-common

sudo apt-get remove docker docker-engine docker.io
s sudo apt update 
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt update
sudo apt-get install docker-ce
```

- [ ] Step1 阿里镜像安装 docker
```
# step 1: 安装必要的一些系统工具
sudo apt-get update
sudo apt-get -y install apt-transport-https ca-certificates curl software-properties-common
# step 2: 安装GPG证书
curl -fsSL http://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
# Step 3: 写入软件源信息
sudo add-apt-repository "deb [arch=amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable"
# Step 4: 更新并安装 Docker-CE
sudo apt-get -y update
sudo apt-get -y install docker-ce
```

- [ ] Step2 镜像加速
```
sudo su -
echo { >> /etc/docker/daemon.json
echo \"registry-mirrors\": [\"https://registry.docker-cn.com\"]  >> /etc/docker/daemon.json
echo } >> /etc/docker/daemon.json
exit
sudo service docker stop 
sudo service docker start
```
- [ ] Step3 安装服务
```
sudo docker login --username=luckytedy@sina.com registry.cn-hangzhou.aliyuncs.com
<密码咨询管理员>
sudo chown $USER:$USER ~/.docker -R
sudo chown $USER:docker /var/run/docker.sock

docker volume create mongodbdata

docker network create -d bridge face-net

sh -c "$(curl -fsSL http://biz-demo.cloudnapps.com/install-face-recog.sh )" face-recog config_xxx.tar
<config_xxx.tar咨询管理员>

```
- [ ] Step4 启动服务
```
cd config/face-counter
./linux-run.sh

```
- [ ] Step5(可选) 自启动服务
```
sudo vi /etc/init.d/face-cog.sh

#!/bin/bash
cd /home/ubuntu/Desktop
sh -c "$(curl -fsSL http://biz-demo.cloudnapps.com/install-face-recog.sh )" face-recog config_xxx.tar
sh ./config_xxx/face-counter/linux-run.sh

sudo chmod +x /etc/init.d/face-cog.sh
sudo vim /lib/systemd/system/face-cog.service
```
```service
[Unit]
Description=face-cog
After=network.target

[Service]
TimeoutStartSec=30
ExecStart=/bin/bash /etc/init.d/face-cog.sh
ExecStop=/bin/kill $MAINPID

[Install]
WantedBy=multi-user.target
```
```
# 加入开机启动
systemctl enable face-cog
# 手动启动
systemctl start face-cog
# 查看状态
systemctl status face-cog
# 禁用启动
systemctl disable face-cog
```


- [ ] Step6(可选) 定时关机
```
echo "00 22   * * *   root    shutdown -h now" | sudo tee -a /etc/crontab

```

- [ ] Step7(可选) 安装VNC
64位版本vnc
厂商镜像版本
```
wget "http://biz-demo.cloudnapps.com/VNC-Server-6.3.0-Linux-x64.deb"
sudo dpkg -i VNC-Server-6.3.0-Linux-x64.deb
systemctl enable vncserver-x11-serviced.service
systemctl start vncserver-x11-serviced.service

```