Quantaxis      ubuntu 部署文档
1、git clone https://github.com/hebaochao/QUANTAXIS.git
2、安装docker 
 3、
Wget https://raw.githubusercontent.com/QUANTAXIS/QUANTAXIS/master/config/install_docker.sh
sudo bash install_docker.sh

4、

docker volume create --name=qamg
docker volume create --name=qacode


5、cd 
QUANTAXIS/docker/qa-service/docker-compose.yaml

docker-compose up

6、cd  QUANTAXIS/docker/qaservice_docker.sh
sudo bash qaservice_docker.sh

