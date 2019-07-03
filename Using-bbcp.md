pull data from accre to local
```
bbcp -f -z shengq2@cqs3.accre.vanderbilt.edu:/scratch/cqs/softwares/singularity/cqs-rnaseq.simg cqs-rnaseq.simg
```

push data from local to accre
```
bbcp -f -w 4m --port 5031 -s 16 cqs-rnaseq.simg shengq2@cqs3.accre.vanderbilt.edu:/scratch/cqs/softwares/singularity
```