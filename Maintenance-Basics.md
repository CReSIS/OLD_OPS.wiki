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

## Why are they different?

OPS2 has root access on the single mount-point on SNFS1, OPS does not. The `service` command must be run as root on CentOS Linux.