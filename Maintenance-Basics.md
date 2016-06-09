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
