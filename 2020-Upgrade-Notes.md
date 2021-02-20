
# Install Oracle VirtualBox
Install Oracle VirtualBox if you do not already have it

# Download VirtualBox Image

1. Download CentOS CentOS 7.8.2003 - Graphical Desktop Installation (about 3 GB uncompressed). https://www.linuxvmimages.com/images/centos-7/  
2. After download, unzip the VirtualBox Image
3. Later, you will need the password which you can then change. The VBox's username and password is `centos`
4. The VBox's default IP address is 10.0.2.15
5. The VBox host only adapter IP address is usually 192.168.?.?

# Import Appliance

1. Run Oracle VirtualBox
2. Consider adjusting CPU and memory to a larger amount than the default. More is better, but needs to be balanced with your available system resources.

# Settings for VirtualBox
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