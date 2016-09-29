Tech Support
Michael: 202-431-8526

[[https://github.com/matthewfincher/blacksky/blob/master/images/twistlock-console.png|alt=twistlock]]

### AWS EC2 Instance

**Name:** `SecDevOps-Twistlock`

**OS:** `CentOS 7`

**Instance Type:** `c4.xlarge`

_NOTE: c4.xlarge was selected because Twistlock registry scanning requires 2GB of RAM and 4 CPUs._

```
ssh -i "SecDevOps-001.pem" centos@ec2-52-91-171-62.compute-1.amazonaws.com
```

**Twistlock Console:** http://52.91.171.62:8081

**UN:** Admin

**PW:** \<breakfast\>

_NOTE: Twistlock is registered with a developer license_

***

**[Install Twistlock Console and Defender](https://twistlock.desk.com/customer/en/portal/articles/2386877-install-twistlock)**
```
$ sudo yum update

# Docker
$sudo tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF

$ sudo yum install docker-engine -y
$ sudo service docker start
$ docker run hello-world

# twistlock
$ yum install wget -y
$ wget https://cdn.twistlock.com/cc6aaa98/twistlock-1-5-48.tar.gz
$ chmod +x twistlock.sh
$ sudo ./twistlock.sh -s onebox
```
Where:
```
-s: Agree to EULA.
onebox: Install all Twistlock components onto a single server.
```
Verify that Twistlock has been properly installed...
```
$ sudo docker ps --format "table {{.ID}}\t{{.Status}}\t{{.Names}}"
```

***

###[Twistlock Jenkins plugin](https://twistlock.desk.com/customer/portal/articles/2325463)

**Vulnerability scanning for CI pipeline.**

After Jenkins builds a container image, the Twistlock plugin scans it for vulnerabilities.

1. An engineer commits a change for a container under development. The commit triggers a build.

2. Jenkins builds the container image.

3. As part of the build process, Jenkins calls the Twistlock plugin. The plugin collects data about the packages and binaries included in the image and sends them to Console for analysis.

4.  Console returns a list of vulnerabilities to the plugin, which passes them to Jenkins.

5. Twistlock passes or fails the build. The results of the scan are aggregated into a report, and presented in the Jenkins portal.

***

###[Twistlock Technology Overview](https://twistlock.desk.com/customer/en/portal/topics/900261-technology-overviews/articles)

[[https://github.com/matthewfincher/blacksky/blob/master/images/twistlock-architecture.png]]
 
***
 
###[The Twistlock API](https://twistlock.desk.com/customer/en/portal/topics/876139-twistlock-api/articles)

1. **[Automate Defender install](https://twistlock.desk.com/customer/en/portal/articles/2212554-automate-defender-install)**

1. **[Twistlock Console API](https://customer.twistlock.com/#/docs)**

