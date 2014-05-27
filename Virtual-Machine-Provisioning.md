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

## System Update and PGDG Repo

```
# UPDATE SYSTEM
yum update -y

# INSTALL THE PGDG REPO
cd ~ && cp -f /vagrant/conf/software/pgdg-centos93-9.3-1.noarch.rpm ./
rpm -Uvh pgdg-centos93-9.3-1.noarch.rpm
rm -f pgdg-centos93-9.3-1.noarch.rpm
```

This updates the system and installes the PGDG repository which is used in install the most recent postgres/postgis and dependencies using YUM.

## Python 2.7 and VirtualEnv

```
# INSTALL DEPENDENCIES
yum install -y python-pip zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel
python-pip install --upgrade nose

# INSTALL PYTHON 2.7.6
cd ~ && cp -f /vagrant/conf/software/Python-2.7.6.tar.xz ./
tar xf Python-2.7.6.tar.xz
cd Python-2.7.6
./configure --prefix=/usr --enable-shared LDFLAGS="-Wl,-rpath /usr/lib"
make && make altinstall
cd ~ && rm -rf Python-2.7.6 && rm -f Python-2.7.6.tar.xz

# INSTALL AND ACTIVATE VIRTUALENV
pip install virtualenv
virtualenv -p /usr/bin/python2.7 /usr/bin/venv
source /usr/bin/venv/bin/activate
```

This section installs Python 2.7.6 from source inside of a virtual environment (contained python binary and libraries separated from system level python) and then activates the vituralenv. All future python use/installs are inside the virtual environment (within this script).

## Apache Web Server

```
# INSTALL APACHE HTTPD
yum install -y httpd httpd-devel

# INSTALL MOD_WSGI (COMPILE WITH Python27)
cd ~ && cp -f /vagrant/conf/software/mod_wsgi-3.4.tar.gz ./
tar xvfz mod_wsgi-3.4.tar.gz
cd mod_wsgi-3.4/
./configure --with-python=/usr/bin/python2.7
LD_RUN_PATH=/usr/lib make && make install
cd ~ && rm -f mod_wsgi-3.4.tar.gz && rm -rf mod_wsgi-3.4
```

This section installs Apache HTTP web server (httpd) and Mod-WSGI. Mod WSGI is used by Django (Django takes a WSGI request object from Apache and processes it).

## CONFIGURATION FILES

A series of text configuration files are written to the server. A summary is given here.

`/etc/httpd/conf.d/djangoWsgi.conf` allows Apache to communicate with a Django application.

`/etc/httpd/conf.d/geoserverProxy.conf` allows the URL /geoserver to point to the GeoServer web application hosted by apache tomcat (localhost:8080/geoserver)

`/var/www/sites/$serverName/conf/$appName.conf` is the primary apache configuration file setting up path aliases and the basic server details

`/var/www/sites/$serverName/cgi-bin/proxy.cgi` a stock configuration provided by openlayers for cross-domain requests. Not currently used, but future-proofs the openlayers implementation. The servername is written into the allowed hosts in this configuration.

`/etc/crontab` is the configuration for cron (timed tasks) that take place on the server.

## Java Installation

```
# COPY INSTALLATION FILES
cd ~
cp /vagrant/conf/software/jre-8-linux-x64.rpm ./
cp /vagrant/conf/software/jai-1_1_3-lib-linux-amd64-jre.bin ./
cp /vagrant/conf/software/jai_imageio-1_1-lib-linux-amd64-jre.bin ./

# INSTALL JAVA JRE
rpm -Uvh jre*
alternatives --install /usr/bin/java java /usr/java/latest/bin/java 200000
rm -f jre-8-linux-x64.rpm

# INSTALL JAI
cd /usr/java/jre1.8.0/
chmod u+x ~/jai-1_1_3-lib-linux-amd64-jre.bin
~/jai-1_1_3-lib-linux-amd64-jre.bin
rm -f ~/jai-1_1_3-lib-linux-amd64-jre.bin

# INSTALL JAI-IO
export _POSIX2_VERSION=199209 
chmod u+x ~/jai_imageio-1_1-lib-linux-amd64-jre.bin 
~/jai_imageio-1_1-lib-linux-amd64-jre.bin 
rm -f ~/jai_imageio-1_1-lib-linux-amd64-jre.bin && cd ~
```

This section installs JAVA JRE / JAVA JAI / JAVA JAI-I/O. User input (accepting two license agreements) is needed in the section of code when run.

## PostgreSQL + PostGIS configuration

```
pgDir=$snfsBasePath'pgsql/9.3/'
pgPth=$snfsBasePath'pgsql/'

# EXCLUDE POSTGRESQL FROM THE BASE CentOS RPM
sed -i -e '/^\[base\]$/a\exclude=postgresql*' /etc/yum.repos.d/CentOS-Base.repo 
sed -i -e '/^\[updates\]$/a\exclude=postgresql*' /etc/yum.repos.d/CentOS-Base.repo 

# INSTALL POSTGRESQL
yum install -y postgresql93* postgis2_93* 

# INSTALL PYTHON PSYCOPG2 MODULE FOR POSTGRES
export PATH=/usr/pgsql-9.3/bin:"$PATH"
pip install psycopg2
```

This section installs PostgreSQL (server,libs,...) and PostGIS (server,libs,...)

```
if [ $newDb -eq 1 ]; then
	
	# MAKE THE SNFS1 MOCK DIRECTORY IF IT DOESNT EXIST
	if [ ! -d $pgPth ]
		then
			mkdir -p $pgPth
			chown postgres:postgres $pgPth
			chmod 700 $pgPth
	fi
	
	# INITIALIZE THE DATABASE CLUSTER
	cmdStr='/usr/pgsql-9.3/bin/initdb -D '$pgDir
	su - postgres -c "$cmdStr"
	
	# WRITE PGDATA and PGLOG TO SERVICE CONFIG FILE 
	sed -i "s,PGDATA=/var/lib/pgsql/9.3/data,PGDATA=$pgDir,g" /etc/rc.d/init.d/postgresql-9.3
	sed -i "s,PGLOG=/var/lib/pgsql/9.3/pgstartup.log,PGLOG=$pgDir/pgstartup.log,g" /etc/rc.d/init.d/postgresql-9.3
	
	# CREATE STARTUP LOG
	touch $pgDir"pgstartup.log"
	chown postgres:postgres $pgDir"pgstartup.log"
	chmod 700 $pgDir"pgstartup.log"

	# SET UP THE POSTGRESQL CONFIG FILES
	pgConfDir=$pgDir"postgresql.conf"
	sed -i "s,#port = 5432,port = 5432,g" $pgConfDir
	sed -i "s,#track_counts = on,track_counts = on,g" $pgConfDir
	sed -i "s,#autovacuum = on,autovacuum = on,g" $pgConfDir
	sed -i "s,local   all             all                                     peer,local   all             all                                     trust,g" $pgConfDir

	# START UP THE POSTGRESQL SERVER
	service postgresql-9.3 start

	# CREATE THE ADMIN ROLE
	cmdstring="CREATE ROLE "$dbUser" WITH SUPERUSER LOGIN PASSWORD '"$dbPswd"';"
	psql -U postgres -d postgres -c "$cmdstring"

	# CREATE THE POSTGIS TEMPLATE
	cmdstring="createdb postgis_template -O "$dbUser 
	su - postgres -c "$cmdstring"
	psql -U postgres -d postgis_template -c "CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;"

fi
```

If a new database is being installed this code initializes the database server, sets directory permissions, modifies the postgresql configuration, creates the admin user and postgis_template database. Finally the acutal ops (dbName) database is created.

## Python Package Installation

```
# INSTALL PACKAGES WITH PIP
pip install Cython 
pip install geojson ujson django-extensions simplekml pylint
pip install --pre line_profiler

# INSTALL NUMPY/SCIPY 
yum -y install atlas-devel blas-devel
pip install numpy
pip install scipy

# INSTALL GEOS
yum -y install geos-devel
```

Pip and Yum are used to install all of the needed python packages.

## NEXT