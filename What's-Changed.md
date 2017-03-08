# Changes since v2

* Completely re-written in python2|3, flask and leverages SQLite as a default.
* Focus on simplicity and speed (simple REST interface built on top of latest ZeroMQ framework).
* Removed csirtg-smrt (formally cif-smrt) from the core as a standalone tool.
* Abstracted out [csirtg-indicator protocol](https://github.com/csirtgadgets/csirtg-indicator-py] as a standalone protocol.
* Rebuilt deployment kit using Ansible.
* Docker-Friendly.