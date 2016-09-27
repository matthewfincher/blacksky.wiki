[[http://www.clipartkid.com/images/659/difficult-coloring-pages-for-adults-az-coloring-pages-FWGEt3-clipart.png]]

### [CloudFormation and kube-aws tool for installing Kubernetes on AWS](https://coreos.com/blog/kubernetes-on-aws-cloudformation/)

### [Kubernetes on AWS](https://coreos.com/kubernetes/docs/latest/kubernetes-on-aws.html)

Use the kube-aws CLI tool to automate cluster deployment to AWS and deploy a fully-functional Kubernetes cluster using AWS CloudFormation.

[Kubernetes on AWS](https://github.com/coreos/coreos-kubernetes/tree/master/multi-node/aws)

1. kops “kubernetes-ops” is a complete Kubernetes cluster lifecycle management tool, that supports AWS.
1. CoreOS maintains a CLI tool, kube-aws that will create and manage a Kubernetes cluster based on CoreOS, using AWS tools: EC2, CloudFormation and Autoscaling.
1. Kubernetes getting started guide: [Running Kubernetes on AWS EC2](http://kubernetes.io/docs/getting-started-guides/aws/)

See...
[CoreOS Kubernetes CF Script](https://coreos-kubernetes.s3.amazonaws.com/latest/template.json)


## [compose2kube](https://github.com/kelseyhightower/compose2kube)
Convert docker-compose service files to Kubernetes objects.

**Docker Compose file**
```
web:
  image: nginx
  ports:
    - "80"
database:
  image: postgres
  ports:
    - "5432"
cache:
  image: memcached
  ports:
    - "11211"
```

**Convert to kubernetes objects...**
```
compose2kube -compose-file docker-compose.yml -output-dir output
```

**Generated YAML files**
```
output/cache-rc.yaml
output/database-rc.yaml
output/web-rc.yaml
```

