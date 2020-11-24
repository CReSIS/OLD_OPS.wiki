

https://www.linuxvmimages.com/images/centos-7/  
CentOS CentOS 7.8.2003 - Graphical Desktop Installation

The VBox's password is `centos`

Set NAT adapter (port forward TCP 192.168.111.222:80 to 10.0.2.15:80) and host-only adapter
![](https://i.imgur.com/X89Tbsk.png)

In a terminal in the vbox:
1. sudo -i
1. yum install git
1. git clone https://github.com/cresis/ops.git
1. mv ops/ /vagrant
1. cd /vagrant
1. git checkout reece/centos7
1. sh conf/provisions.sh
