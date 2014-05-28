The Django project is the brains of the OPS server. It's what controls all of the functionality (not including map generation) on the OPS server.

## Django Paths

`/vagrant/conf/django/*` is the GitHub repo checkout location on the OPS server.

`/var/django/*` is the root path to the django project on the OPS server.

To copy a new version of the Django project from the repo to the server enter the following:

```bash
cd /vagrant
git pull
sh conf/tools/updateDjangoProject.sh
````