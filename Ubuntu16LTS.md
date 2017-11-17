# Ubuntu LTS Server EasyButton (5-10min)

## SQLite 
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

## Ubuntu LTS Desktop
[Not supported](https://groups.google.com/forum/#!topic/ci-framework/2A8Hhv9WG-g), make sure you're using the server version.