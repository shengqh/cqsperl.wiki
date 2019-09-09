# Login into ACCRE

In order to use ACCRE, you will need a ssh terminal to connect from you local computer to ACCRE. Usually, putty will be used in Windows-based system but all other terminal should be fine.

If you have gateway maintained by ACCRE (just like CQS), you can connect to gateway directly, otherwise, you need to connect to login.accre.vanderbilt.edu for job control. The difference between gateway and default login server is that you can run hourly or even daily long task at gateway but at most 15 minutes long task at login server.

# Setup 

You need to run following command which only need to be run once.
```
echo "set ssl:verify-certificate false" >> ~/.lftprc
echo "source /scratch/jbrown_lab/path.txt" >> ~/.bashrc
```
The first line is setup lftp which will be used to download data from VANTAGE.
The second line is setup perl library which will be used to perform pipeline scripts generation. 

You may want to check if those lines have been added successfully by:
```
tail ~/.lftprc
tail ~/.bashrc
```

# Download data from VANTAGE

Assume you get username (Brown_1111) and password (#FAKE_PASSWORD) from VANTAGE and want to store your data into folder /scratch/jbrown_lab/data/1111:
```
mkdir /scratch/jbrown_lab/data/1111
cd /scratch/jbrown_lab/data/1111
lftp Brown_1111@shredder.file.vumc.org
```
Once you input the password and login into ftp server successfully, download multiple files by
```
mget *
```
or download whole folder (if there is sub folder) by:
```
mirror
```
When all files are downloaded, type "quit" to quit lftp software.

# Write configuration file


