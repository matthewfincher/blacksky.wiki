****[Understanding Docker Security And Best Practices](https://blog.docker.com/2015/05/understanding-docker-security-and-best-practices/)

# Open Source Tools

## [Docker Bench for Security](https://github.com/docker/docker-bench-security)


## [Clair](https://github.com/coreos/clair)
Vulnerability Static Analysis for Containers

Enable a more transparent view of the security of container-based infrastructure.

## [OpenSCAP Container Compliance](https://github.com/OpenSCAP/container-compliance)
```
oscap-docker image-cve <IMAGE_NAME> [--results OVAL.XML [--report REPORT.HTML]]
```
1. Attaches to docker image at <IMAGE_NAME>
1. Determines OS variant/version
1. Download [CVE](https://cve.mitre.org/index.html) stream applicable to OS
1. Runs vulnerability scan


## [Banyan Collector](https://github.com/banyanops/collector)
A framework to peek inside containers

1. `cd ~/github; git clone https://github.com/banyanops/collector.git`
1. Install Go.
1. Run the following on a Docker Host:
```
$ go get -u github.com/banyanops/collector/...
$ cd ~/github/collector; sudo COLLECTOR_DIR=$PWD $GOPATH/bin/collector index.docker.io openwhere/clavin
```


# Commercial Products

## [Twistlock](https://www.twistlock.com)
Purpose-built Container Security for Docker

* https://github.com/twistlock

**POC: Brian Lake <brian@twistlock.com>  503-701-7516**

1. Requested development version via phone call and email on 09/21 


## [Black Duck](https://www.blackducksoftware.com/)
Secure and manage open source software in applications and containers.
* Application Security
* Container Security

**POC: Bill Claflin <wclaflin@blackducksoftware.com> 781-425-4406 || 617-401-9595**

1. Demo scheduled for Friday 09/23 at 1500 EST 

### [Black Duck Hub](https://www.blackducksoftware.com/products/hub)
$50K annual license + $75K on-premise fee
* Automatically inventory open source in code
* Map to known vulnerabilities
* Manage remediation activities
* Monitor and alert when new threats are reported

### [Black Duck Protex](https://www.blackducksoftware.com/products/protex)
Open source license management product
* Provides a summary of what’s in code
* Jenkins Integration
