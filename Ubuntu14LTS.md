# EasyButton - SQLite
```
$ tar -zxvf cif-3.X.X.tar.gz
$ cd cif-3.X.X
$ cd deployment
$ sudo bash easybutton.sh
$ sudo service csirtg-smrt stop
$ sudo su - cif
$ csirtg-smrt --client cif --fireball -r /etc/cif/rules/default/csirtg.yml -f port-scanners -d
$ cif --itype ipv4
$ cif-tokens
$ sudo service csirtg-smrt start
```

# EasyButton - Elasticsearch
```
$ tar -zxvf cif-3.X.X.tar.gz
$ cd cif-3.X.X/deployment/ubuntu14
$ sudo bash bootstrap_elasticsearch.sh
$ sudo su - cif
$ csirtg-smrt --client cif --fireball -r /etc/cif/rules/default/csirtg.yml -f port-scanners -d
$ cif --itype ipv4
$ cif-tokens
```