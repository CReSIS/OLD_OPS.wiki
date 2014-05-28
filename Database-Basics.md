## Paths

`/cresis/snfs1/web/[ops or ops2]/pgsql/*` is the database data directory which contains the data and configuration.

## Executing Queries

As root enter `su postgres -c "psql ops"` to access the PSQL command-line interface. From here you can enter SQL directly on the database. (DO SO CAUTIOUSLY)

Enter `\q` to quit PSQL.