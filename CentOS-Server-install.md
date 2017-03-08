CIFers,

During test with CentOS, one must install requirements before running the deployment script.

bash
```
download and tar - https://github.com/csirtgadgets/bearded-avenger/releases
$ sudo rpm -iUvh http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
$ sudo yum install -y gcc python-pip python-devel git libffi-devel openssl-devel
$ wget https://bootstrap.pypa.io/ez_setup.py && python ez_setup.py

cd cif or bearded-avenger
$ pip install -r requirements.txt
```

