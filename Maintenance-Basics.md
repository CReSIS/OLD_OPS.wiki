## OPS

To stop the server:

```bash
sudo -i
service httpd stop
service tomcat6 stop
su postgres
/usr/pgsql-9.3/bin/pg_ctl stop -m fast -D /cresis/snfs1/web/ops/pgsql/9.3
```

To start the server:

```bash
sudo -i
su postgres
/usr/pgsql-9.3/bin/pg_ctl start -D /cresis/snfs1/web/ops/pgsql/9.3
exit # to log out of postgres and run the next commands as root
service tomcat6 start
service httpd start
```

## OPS2

To stop the server:

```bash
sudo -i
service httpd stop
service tomcat6 stop
service postgresql-9.3 stop
```

To start the server:

```bash
service postgresql-9.3 start
service tomcat6 start
service httpd start
```

## Why are they different?

OPS2 has root access on the single mount-point on SNFS1, OPS does not. The `service` command must be run as root on CentOS Linux.