# Build an OPS VM
The OPS is distributed on pre-built VM's. These must be built when changes are made.

### Template VM
The OPS template VM is called ops.base.ova and is located on /cresis/scratch1/projects/ops/builds/.

This VM has CentOS Linux installed, a few additional packages, and the OPS git repo cloned locally.

### Create a new build from the template VM
* Import and boot the template VM
* Open a terminal and enter the following code:

`sudo -i`
`yum update -y`
`cd /vagrant && git pull`
`reboot`

Note if you get any errors with the `git pull` you may need to execute (after `cd /vagrant`) `git checkout .` (don't forget the ".") to revert any changes in the local repository.

* After the VM is rebooted log in and open the terminal, enter the following code:

`sudo -i`
`cd /vagrant`
`sh conf/provisions.sh`

* CURRENT ISSUE, a user with create permissions must manually be created. See:

[createUserExample.py](https://github.com/CReSIS/OPS/blob/master/conf/tools/createUserExample.py)

* After the VM is provisioned (30-40 minutes) you can check run the tests. Open MATLAB (cresis only) and run the following command:

`opsTests`

* If all tests pass the OPS VM is provisioned and running. Finally you can make sure the GeoPortal is working by visiting [192.168.111.222](192.168.111.222) in your local computers browser.

* To finish up the process enter the following commands in a new terminal (close all others):

`sudo -i`
`yum clean all`
`history -c`
`exit`
`history -c`
`exit`
`shutdown -h now`

* In Oracle VirtualBox VM Manager right-click on the bare VM and rename the VM.

`ops-build-[yyyy-mm-dd]`

* In Oracle VirtualBox VM Manager select `File > Export Appliance` and select the renamed VM. Select the `/cresis/scratch1/projects/ops/builds/[ouputName].ova` as the directory and OVF 1.0 as the format.