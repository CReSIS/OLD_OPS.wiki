Updating OPS
In general, it is advised to follow the “if it ain’t broke…” school of thought.  However, occasionally new packages or features are added, efficiency improvements are made, or the current version of the software falls past its support date.  As a best practice, it is best to test upgrades within a virtual machine using the test database.  Before modifying the production box, it is also advisable to create a backup of the database should something go awry.  To do so [ADD BACKUP page].  To upgrade software, follow the steps outlined below.


## Linux Software

Updating ANY software installed with yum is simple:

`yum update [PACKAGE]`

[Some Docs](http://www.centos.org/docs/5/html/yum/sn-updating-your-system.html)

Consider a reboot on major software changes. Always reboot on kernel changes.

## Python Software

Make sure the virtual environment is activated `source /usr/bin/venv/bin/activate`

Updating ANY software intalled with Python is simple:

`pip install --upgrade [PACKAGE]`

[Some Docs](https://pypi.python.org/pypi/pip)

Generally no reboot is needed on python upgrades.

To upgrade Django:
As of 11/01/15, dganjo requires no migrations (read more here: https://docs.djangoproject.com/en/1.8/topics/migrations/).  If at all possible, it is advisable to avoid migrations, as they create an extra layer between Django and the database, and have the potential to slow down the system.

cd /var/django/ops
source /usr/bin/venv/bin/activate
(venv) pip install -U Django

source /usr/bin/venv/bin/activate
python manage.py test

If that is successful, change the version number within provions.sh (currently line 480), rebuild the VM (see ## for instructions), create a new image (see ## for instructions), test again, and then add the image to the OPS file.

To upgrade Geoserver


To upgrade PostgreSQL/PostGIS


To upgrade CentOS/LAMP stack/system
Do be added

VirtualBox
Upgrades to virtualBox should not affect the OPS in any way.  However, you should run at least V 4.3.10.  Previous versions WILL affect OPS functionality.

## Software Upgrade Warnings

ALWAYS read through changelogs (mainly for python software, linux is almost always backwards compatible). Basically, understand what your updating and why. Do you need to update? <- Always ask this question first.