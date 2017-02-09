# RHEL 7



## Install Docker

### _[Get Docker for Red Hat Enterprise Linux](https://docs.docker.com/engine/installation/linux/rhel/)_

```
sudo yum install -y yum-utils

sudo yum-config-manager \
    --add-repo \
    https://docs.docker.com/engine/installation/linux/repo_files/centos/docker.repo
    
sudo yum makecache fast

sudo yum list docker-engine.x86_64  --showduplicates |sort -r

sudo yum -y install docker-engine

sudo systemctl start docker

sudo systemctl enable docker

sudo systemctl status docker

sudo docker run hello-world
```

### _[Post-installation steps for Linux](https://docs.docker.com/engine/installation/linux/linux-postinstall/)_

WARNING: The **docker** group grants privileges equivalent to the root user. For details on how this impacts security in your system, see [Docker Daemon Attack Surface](https://docs.docker.com/engine/security/security/#docker-daemon-attack-surface).
sudo groupadd docker

```
sudo groupadd docker

sudo usermod -aG docker $USER

sudo reboot

docker run hello-world

docker rmi $(docker images -q)
```

## Install Landscapes v2.0.0 