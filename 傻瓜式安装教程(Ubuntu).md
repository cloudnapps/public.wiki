- [ ] 安装 docker
```
sudo apt-get update
sudo apt-get install curl
sudo apt-get install openssh-server

sudo apt-get remove docker docker-engine docker.io sudo apt update 
sudo apt-get install apt-transport-https 　 ca-certificates 　 curl 　 software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt update
sudo apt-get install docker-ce
```
- [ ] 镜像加速
```
sudo su -
echo { >> /etc/docker/daemon.json
echo \"registry-mirrors\": [\"https://registry.docker-cn.com\"]  >> /etc/docker/daemon.json
echo } >> /etc/docker/daemon.json
exit
sudo service docker stop 
sudo service docker start
```
- [ ] 安装服务
```
sudo docker login --username=luckytedy@sina.com registry.cn-hangzhou.aliyuncs.com
<密码咨询管理员>

sudo docker volume create mongodbdata

sudo chown ubuntu:ubuntu .docker -R
sudo chown ubuntu:docker /var/run/docker.sock

sudo docker network create -d bridge face-net

sh -c "$(curl -fsSL http://biz-demo.cloudnapps.com/install-face-recog.sh )" face-recog config_xxx.tar
<config_xxx.tar咨询管理员>


```
- [ ] 启动服务
```
cd config/face-counter-multiple
./linux-run.sh