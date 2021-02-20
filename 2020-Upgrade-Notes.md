

https://www.linuxvmimages.com/images/centos-7/  
CentOS CentOS 7.8.2003 - Graphical Desktop Installation

The VBox's password is `centos`

Set NAT adapter ~~(port forward TCP 192.168.111.222:80 to 10.0.2.15:80)~~ _(port forwarding appears to be unnecessary)_ and host-only adapter  
![](https://i.imgur.com/X89Tbsk.png)  
Recommend setting General>Advanced>Shared Clipboard to Bidirectional
  
Increasing memory is recommended 
  
In a terminal in the box:
```bash
sudo -i
yum install -y git
git clone https://github.com/cresis/ops.git /vagrant
cd /vagrant
git checkout reece/centos7
sh conf/provisions.sh
```
Allow the box to reboot and then rerun the script to finish after-boot steps:
```bash
sudo -i
cd /vagrant
sh conf/provisions.sh
```
Add Vbox's internal 192... IPv4 to settings.py ALLOWED_HOSTS  
Add host-only adapter's IP (visible from host computer) to authip.py's AUTHORIZED_IPS  
OPS is then accessible from outside the box at the VBox's internal 192... IPv4 address  
From within the box, it should be accessible at 10.0.2.15