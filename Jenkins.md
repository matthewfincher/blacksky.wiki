### Install Docker

```
$ sudo yum update -y
$ sudo yum install docker -y
$ sudo service docker start
$ sudo usermod -a -G docker ec2-user
$ sudo usermod -aG docker jenkins

$ cat /etc/group

$ docker info
```