# CentOS7 | RHEL7
## SQLite (5-10min)
1. Install CentOS73 [7.4 may have some odd python issues and is unsupported at the moment](CentOS74)
1. pull the [latest release of the DeploymentKit](https://github.com/csirtgadgets/bearded-avenger-deploymentkit/releases)  
1. bash the easy-button  
```
$ tar -zxvf bearded-avenger-deploymentkit-3.0.x.tar.gz
$ cd bearded-avenger-deploymentkit-3.0.x
$ sudo bash easybutton.sh
```

## ElasticSearch
1. pull the [latest release of the DeploymentKit](https://github.com/csirtgadgets/bearded-avenger-deploymentkit/releases)  
1. bash the easy-button  
```
$ tar -zxvf bearded-avenger-deploymentkit-3.0.x.tar.gz
$ cd bearded-avenger-deploymentkit-3.0.x
$ CIF_ANSIBLE_ES=localhost:9200 sudo bash easybutton.sh
```

# Advanced Help
[Stuck, need some more advanced help?](https://csirtg.io/support)