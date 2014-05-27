Updated 05/27/2014 for [conf/provisions.sh VERSION](https://github.com/CReSIS/OPS/commit/71f2d55501248f2ab4be9ed4587de5e751efee25)

## STATIC INPUT PARAMETERS (USER CAN MODIFY WITH CAUTION)

`preProv` installs basic libraries on linux not included on the CReSIS CentOS template

`newDb` installs and configures a new database system

`serverName` used to set the server name and other properties throughout the system

`serverAdmin` default is "root" but this could be set to an email

`appName` controls the name of the application throughout (should probably stay ops)

`dbName` sets the name of the database

`installPgData` if set the bulkloader (requiring datapacks) is used. At this update it doesn't work.

`snfsBasePath` the base path to the system on snfs1 (eg. "/cresis/snfs1/web/ops2/")

`webDataDir` controls the path for output data from Django (CSV,KML,etc ...)

## GETTING USER INPUT

`read -s -p "Database User (default=admin): " dbUser && printf "\n";`
`read -s -p "Database Password (default=pubAdmin): " dbPswd && printf "\n";`
`echo -e $dbPswd > /etc/db_pswd.txt;`

This section gets the username and password from the user. It can be changed when provisioning in the production system. The defaults (still need to be entered) are shown.

## Pre-Provisioning

If `preProv` is set to 1 this section will be run.

```
if [ $preProv -eq 1 ]; then

	cd ~ && cp /vagrant/conf/software/epel-release-6-8.noarch.rpm ./
	rpm -Uvh epel-release-6*.rpm
	rm -f epel-release-6-8.noarch.rpm
	yum update -y
	yum groupinstall -y "Development Tools"
	yum install -y gzip gcc unzip rsync wget git
	iptables -F
	iptables -A INPUT -p tcp --dport 22 -j ACCEPT #SSH ON TCP 22
	iptables -A INPUT -p tcp --dport 80 -j ACCEPT #HTTP ON TCP 80
	iptables -A INPUT -p tcp --dport 443 -j ACCEPT #HTTPS ON TCP 443
	iptables -P INPUT DROP
	iptables -P FORWARD DROP
	iptables -P OUTPUT ACCEPT
	iptables -A INPUT -i lo -j ACCEPT
	iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
	/sbin/service iptables save
	/sbin/service iptables restart

fi
```

Lines 1-3 install the EPEL (Extra Packages for Enterprise Linux) repository. The system is updated `yum update -y`. Many basic system tools are installed, iptables is set correctly to accept 22/80/443 connections.

## Geoserver Data Directory

```
geoServerStr="GEOSERVER_DATA_DIR="$snfsBasePath"geoserver"
echo $geoServerStr >> ~/.bashrc
. ~/.bashrc
```

This sets the GEOSERVER_DATA_DIR environment variable which is used by the Apache Tomcat application server and GeoServer web application to search for the data path.

## SYSTEM UPDATE AND PGDG REPO

```
# UPDATE SYSTEM
yum update -y

# INSTALL THE PGDG REPO
cd ~ && cp -f /vagrant/conf/software/pgdg-centos93-9.3-1.noarch.rpm ./
rpm -Uvh pgdg-centos93-9.3-1.noarch.rpm
rm -f pgdg-centos93-9.3-1.noarch.rpm
```

This updates the system and installes the PGDG repository which is used in install the most recent postgres/postgis and dependencies using YUM.

## NEXT