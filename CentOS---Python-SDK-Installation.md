Follow these steps to install python sdk for bearded avenger

bash
```
$ yum -y update
$ sudo rpm -iUvh http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
$ sudo yum install -y gcc python-pip python-devel git libffi-devel openssl-devel
$ wget https://bootstrap.pypa.io/ez_setup.py && python ez_setup.py
$ pip install -r requirements.txt
$ pip install git+https://github.com/csirtgadgets/bearded-avenger-sdk-py
```