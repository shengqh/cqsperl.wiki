当升级到新的R版本后，往往会出现老版本的R包出错，这时候需要进行更新：

1)先将原来的Rlibrary重命名为Rlibrary_old

2)列举所有已经安装的包
```
oldpkgs=installed.packages(lib.loc="/scratch/cqs/shengq1/Rlibrary_old")
```

3)通过BioConductor安装新包到新的目录下
```
source("http://bioconductor.org/biocLite.R")
biocLite(lib="/scratch/cqs/shengq1/Rlibrary")
biocLite(rownames(oldpkgs),lib="/scratch/cqs/shengq1/Rlibrary")
```