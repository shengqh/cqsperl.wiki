pull data from accre to local
```
bbcp -z shengq2@cqs3.accre.vanderbilt.edu:/scratch/cqs/softwares/bbcp bbcp
```

push data from local to accre
```
bbcp -f -w 4m --port 5031 -s 16 cqs-rnaseq.simg shengq2@cqs3.accre.vanderbilt.edu:/scratch/cqs/softwares/singularity
```