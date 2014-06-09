## Paths

`/cresis/snfs1/web/[ops or ops2]/pgsql/*` is the database data directory which contains the data and configuration.

## Executing Queries

As root enter `su postgres -c "psql ops"` to access the PSQL command-line interface. From here you can enter SQL directly on the database. (DO SO CAUTIOUSLY)

Enter `\q` to quit PSQL.

## Database Tuning

[Tuning Your PostgreSQL Serve (PostgreSQL Wiki)](https://wiki.postgresql.org/wiki/Tuning_Your_PostgreSQL_Server)

## ER Diagram

![](https://www.lucidchart.com/publicSegments/view/538616a8-c4d0-47cf-afdb-70e50a00492b/image.png)

## Database Backup