

https://www.linuxvmimages.com/images/centos-7/
CentOS CentOS 7.8.2003 - Graphical Desktop Installation

1. sudo -i
1. yum install git
1. git clone https://github.com/cresis/ops.git
1. mv ops/ /vagrant
1. cd /vagrant
1. git checkout reece/centos7
1. sh conf/provisions.sh
1. NAT adapter (port forward TCP 192.168.111.222:80 to 10.0.2.15:80) and host-only adapter
![](https://drive.google.com/file/d/1lxbjl1Dre1tPeKwFHkJVAIK8q38nBOC3/view?usp=sharing)