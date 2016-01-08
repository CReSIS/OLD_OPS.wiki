GeoServer drives all of the map generation on the server.

***
**[GeoServer Paths](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#geoserver-paths)**

**[Proxy](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#proxy)**

**[External Data Directory](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#external-data-directory)**

**[JAVA](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#java)**

**[Wen Admin](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#web-admin)**

**[SQL Views](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#sql-views)**

**[Requests](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#requests)**

**[GeoServer via MATLAB](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#geoserver-via-matlab)**

**[Upgrading GeoServer](https://github.com/CReSIS/OPS/wiki/GeoServer-Basics#upgrading-geoserver)**
***
## GeoServer Paths

`/var/lib/tomcat6/webapps/geoserver.war` Is the actual GeoServer application running under the tomcat6 web application server.

`/cresis/snfs1/web/[ops or ops2/geoserver/*` Is the GeoServer data directory (custom OPS directory) that contains all of the configuration and data used by GeoServer.

## Proxy

A proxy is used to expose GeoServer to Apache HTTP so it can be accessed from the web.

```
ProxyRequests Off
ProxyPreserveHost On

<Proxy *>
	Order deny,allow
	Allow from all
</Proxy>

ProxyPass /geoserver http://localhost:8080/geoserver
ProxyPassReverse /geoserver http://localhost:8080/geoserver"
```

This file is located at `/etc/httpd/conf.d/geoserverProxy.conf` andis pretty simple. Essentially is just forwards requests to [site]/geoserver to localhost:8080/geoserver on the OPS server.

## External Data Directory

Using an external data directory allows us to keep the custom OPS GeoServer configuration in the OPS repo and copy it around as needed when changes are made. It also allows for us to do in-place upgrades of the GeoServer WAR (the actual program) without touching the data and configuration.

## JAVA

GeoServer is a JAVA application and there are some things that can be optimized in the JAVA installation for GeoServer.

First we use Oracle Java JRE (Currently 8) which is the most performant JAVA for GeoServer.

Additionally we install native (local) versions of Java JAI and Java JAI/IO which allow for native rendering of WMS data. Bascially just a speed bump (small though.)

The installation of JAVA is done in provisions.sh

```bash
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

## Web Admin

The web admin interface (for configuring GeoServer) can be assed by going to [site]/geoserver. You will need to log-in.

NEVER modify this in production!!!

The proper step is to modify if on a local VM (THEN TEST TEST TEST!), commit and push the changes, then pull and copy the changes on the production server.

## SQL Views

We use SQL views to do a lot of custom map generation on the geoserver. You can read more about SQL views [here](http://docs.geoserver.org/stable/en/user/data/database/sqlview.html)

## Requests

Making requests to GeoServer is really simple, but you should almost never do it manually. Any good library that uses GeoServer will have some build in method for generating a WMS request. Detailed docs on WMS are [here](http://docs.geoserver.org/stable/en/user/services/wms/reference.html)

## GeoServer via MATLAB

MATLAB's mapping library has built-in tools for accesing data in GeoServer. See the imb.mapwin.get_map code in the picker for some good examples.

More information [here](http://www.mathworks.com/help/map/index.html) under the "Web Maps" section.

## Upgrading GeoServer

As GeoServer releases new versions you may want to upgrade. First read the changelog and note any non-backwards compatible changes and address them. If all is well you can simply swap the geoserver.war file with the new one, and run updateGeoserver.sh Easy!

Because the GEOSERVER_DATA_DIR linux environment variable is set the new software will automatically recognize the OPS custom configuration and data and continue to run as expected.