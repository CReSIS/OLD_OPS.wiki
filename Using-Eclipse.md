Eclipse is an Integrated Development Environment (IDE) that can be used to write and debug code. To set up Eclipse to work on an OPS development Virtual Machine, see [Installing and Configuring Eclipse](https://github.com/CReSIS/OPS/wiki/Installing-and-Configuring-Eclipse).

In addition to this page, please consult the [PyDev](http://pydev.org/manual.html) and [Eclipse] (http://help.eclipse.org/luna/index.jsp) documentation for how to use eclipse with Python code.

## Getting started with eclipse
* Use the command `eclipse&` as root to start eclipse from a terminal.
* The standard 'PyDev' perspective is useful for browsing and writing code.
* Use `Window -> Open Perspective -> Other -> Debug` to open the standard debugging perspective. 
* Eclipse is highly customizable and includes many features out of the box. Use Window -> Preferences to adjust settings.
* New plugins for Eclipse can be installed using the Help -> Install New Software wizard.

## Using Eclipse with the OPS Django project
* In the PyDev Package Explorer, one can right-click the OPS project and use `Django -> Shell with django environment` to start a Django shell. This is the equivalent of doing the following in a terminal: 
```bash
cd /var/django/ops
source /usr/bin/venv/bin/activate
python manage.py shell
```
* One can save custom manage.py commands by right clicking the OPS project in the PyDev package Explorer and using the `Django ->  Custom command` interface. This makes executing frequent manage.py commands a snap. [Here](https://docs.djangoproject.com/en/1.6/ref/django-admin/#available-commands) are the Django manage.py commands.

## Debugging in Eclipse
Use the Debug perspective for debugging.

* The 'Console' View in the Debug perspective shows output, notices and warnings/errors. One can add a new console by pressing the 'Open Console' button at the upper left side of the Console view. The PyDev console can be used to enter python code (use of the Django shell is recommended - see above). A Debug console can be opened during a debugging session. This will allow one to enter commands within the context of the currently running process. 

* The other Debug perspective views provide important information on the status of a debugging session. The 'Variables' view, for example, shows what variables have been initialized and the values they have at any given time. Use `Window -> Show View` to customize what views are shown in a perspective.


## Using the Remote Debugger in Eclipse
Coming soon!

