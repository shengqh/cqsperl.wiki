https://www.public-health.uiowa.edu/it/support/kb48568/

Mount Drives in a Persistent Manner
Ensure the folder exists for the mount target (e.g. /mnt/m)
Open /etc/fstab and add a line such as the following: 
```
M: /mnt/m drvfs defaults 0 0
```
Reload the fstab file with sudo mount -a