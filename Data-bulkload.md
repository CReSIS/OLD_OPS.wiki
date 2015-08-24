# Data bulkload
If you would like to load a portion of the database when creating a new build, use the following procedure:

### Select the desired data
The OPS template VM is called ops.base.ova and is located on /cresis/scratch1/projects/ops/builds/.

This VM has CentOS Linux installed, a few additional packages, and the OPS git repo cloned locally.

### Create a new build from the template VM
* Import and boot the template VM
* Open a terminal and enter the following code:

`sudo -i`
`yum update -y`
`mkdir -p /vagrant && cd /vagrant`
`git clone https://github.com/cresis/OPS.git .`
`reboot`

* After the VM is rebooted log in and open the terminal, enter the following code:

`sudo -i`
`cd /vagrant`
`sh conf/provisions.sh`
`reboot`

You will be prompted for a database user/password. Accept the defaults be entering `admin` and `pubAdmin`. At some point you will be asked to accept 2 JAVA licence agreements. A `[MORE]` prompt will appear. You can use your space bar to skip to the YES/NO (hit it until you see YES/NO). Type `YES` for both. 

Next, you will be prompted to add django admins. There can be zero or more admins that will be emailed error information if/when django encounters errors. It is recommended that at least one person be on the admin list to receive and deal with such errors.

Finally, you will be asked if django should operate in debug mode. The answer to this question should always be 'no' in a production environment. If working in a development environment, however, activating django's debug mode may provide insight to errors encountered during development. This is the last time you need to give input to the process.

* If one wants to have the eclipse IDE pre-installed and configured for the build, follow [these instructions](https://github.com/CReSIS/OPS/wiki/Installing-and-Configuring-Eclipse).