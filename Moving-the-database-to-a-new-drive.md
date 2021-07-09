To move the database to another drive, disable postgres, rename the data folder, mount the new drive where the data folder was, and then move the data back into the data folder on the new drive
```
service postgresql-12 stop  # Stop postgres
service postgresql-12 status  # Check to make sure it is stopped
mv /db /dbold  # Move old data dir
df -h
lsblk  # Find drive to format (e.g. /dev/sdc)
parted /dev/sdc mklabel gpt  # Format the drive
parted -a opt /dev/sdc mkpart primary ext4 0% 100%  # Partition the entire drive
mkfs.ext4 -L datapartition /dev/sdc1  # Create a filesystem on the partition
e2label /dev/sdc1 opsdatabase  # Relabel the partition

mount -o defaults /dev/sdc1 /db
```
Edit fstab file to automatically mount on startup
```
nano /etc/fstab
```
Add line:
```
LABEL=opsdatabase /db ext4 defaults 0 2
```

```
mv /dbold/* /db  # Move database files back to /db
service postgresql-12 start  # Restart postgresql service
```