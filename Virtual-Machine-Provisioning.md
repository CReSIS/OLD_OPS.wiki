Updated 05/27/2014 for [conf/provisions.sh VERSION](https://github.com/CReSIS/OPS/commit/71f2d55501248f2ab4be9ed4587de5e751efee25)

## STATIC INPUT PARAMETERS (USER CAN MODIFY WITH CAUTION)

`preProv` installs basic libraries on linux not included on the CReSIS CentOS template

`newDb` installs and configures a new database system

`serverName` used to set the server name and other properties throughout the system

`serverAdmin` default is "root" but this could be set to an email

`appName` controls the name of the application throughout (should probably stay ops)

`dbName` sets the name of the database

`installPgData` if set the bulkloader (requiring datapacks) is used. At this update it doesn't work.

`snfsBasePath` the base path to the system on snfs1 (eg. "/cresis/snfs1/web/ops2/")

`webDataDir` controls the path for output data from Django (CSV,KML,etc ...)

## GETTING USER INPUT

