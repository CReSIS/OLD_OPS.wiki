This page describes common maintenance tasks.

When the VM is rebooted, you may need to [stop](#To-stop-the-OPS-services) and then [start](#To-start-the-OPS-services) the OPS services.

***
**[To stop the OPS services](#To-stop-the-OPS-services)**

**[To start the OPS services](#To-start-the-OPS-services)**

***

# To stop the OPS services:

```bash
sudo -i
service httpd stop
service tomcat6 stop
service postgresql-9.3 stop
```

# To start the OPS services:

```bash
sudo -i
service postgresql-9.3 start
service tomcat6 start
service httpd start
```

# Check OPS services

## Tomcat (java)
```
[root@ops3 ~]# ps -ef | grep tomcat
tomcat   13828     1 13 11:59 ?        00:01:12 /usr/java/jre1.8.0//bin/java -server -Xms2048m -Xmx2048m -XX:+UseParallelGC -XX:+UseParallelOldGC -DGEOSERVER_DATA_DIR=/db/geoserver -classpath :/usr/share/tomcat6/bin/bootstrap.jar:/usr/share/tomcat6/bin/tomcat-juli.jar:/usr/share/java/commons-daemon.jar -Dcatalina.base=/usr/share/tomcat6 -Dcatalina.home=/usr/share/tomcat6 -Djava.endorsed.dirs= -Djava.io.tmpdir=/var/cache/tomcat6/temp -Djava.util.logging.config.file=/usr/share/tomcat6/conf/logging.properties -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager org.apache.catalina.startup.Bootstrap start
root     14242 13426  0 12:08 pts/1    00:00:00 grep tomcat
```

## Apache (httpd)
```
[root@ops3 ~]# ps -ef | grep httpd
root     13907     1  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13909 13907  1 11:59 ?        00:00:09 /usr/sbin/httpd
apache   13910 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13911 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13912 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13913 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13914 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13915 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13916 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13917 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13953 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13977 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
apache   13978 13907  0 11:59 ?        00:00:00 /usr/sbin/httpd
root     14249 13426  0 12:08 pts/1    00:00:00 grep httpd
```

## Postgresql (postmaster)
```
[root@ops3 ~]# ps -ef | grep postmaster
postgres 13738     1  0 11:59 ?        00:00:00 /usr/pgsql-9.3/bin/postmaster -p 5432 -D /db/pgsql/9.3/
root     14251 13426  0 12:08 pts/1    00:00:00 grep postmaster
```
