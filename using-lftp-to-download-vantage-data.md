# set lftp option to ignore the "Certificate verification: Not trusted" error
```
vi ~/.lftprc
set ssl:verify-certificate false #add this line
```

# connect vantage server and input the password (assume username is Vickers_3385)
```
lftp Vickers_3385@shredder.file.vumc.org
```

# download files
```
mget *
```

mget can't download folders. Can also use mirror instead.
```
mirror
```

# quit lftp
```
quit
```