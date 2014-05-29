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

## Software Upgrade Warnings

ALWAYS read through changelogs (mainly for python software, linux is almost always backwards compatible). Basically, understand what your updating and why. Do you need to update? <- Always ask this question first.