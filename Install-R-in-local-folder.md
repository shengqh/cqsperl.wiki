1) Make sure a few packages are available. In our cluster system, I load them by:

```
module load X11/.20160819
module load cairo/.1.14.6
module load Pango/.1.40.3
```

2) Install bzip2 from source:

```
wget http://www.bzip.org/1.0.6/bzip2-1.0.6.tar.gz
tar -xzvf bzip2-1.0.6.tar.gz
cd bzip2-1.0.6
make -f Makefile-libbz2_so
make clean
#before make, change "CC=gcc" to "CC=gcc -fPIC" in Makefile
make 
make install PREFIX=/scratch/cqs/shengq2/local 
```

3) Install pcre
```
wget https://ftp.pcre.org/pub/pcre/pcre-8.40.tar.gz
tar -xzvf pcre-8.40.tar.gz
cd pcre-8.40
./configure  --prefix=/scratch/cqs/shengq2/local  --enable-utf8
make -j3
make install
```

4) Prepare R
```
RVER="3.5.0"
wget https://cloud.r-project.org/src/base/R-3/R-${RVER}.tar.gz
tar -xzvf  R-${RVER}.tar.gz
cd R-${RVER}
./configure --with-jpeglib --with-libpng --with-lapack --with-blas --with-tcltk --with-recommended-packages --enable-R-profiling --enable-memory-profiling --with-cairo  --enable-R-shlib  --enable-R-static-lib --prefix=/scratch/cqs/shengq2/R-${RVER} LDFLAGS="-L/scratch/cqs/shengq2/local/lib -fPIC"
```

The key is to include LDFLAGS="-L/scratch/cqs/shengq2/local/lib -fPIC", otherwise it will be failed:
```
checking if bzip2 version >= 1.0.6... no
checking whether bzip2 support suffices... configure: error: bzip2 library and headers are required
```

4) Compile and intall R
```
make
make install
```

5) Check if "cario" has been default bitmapType
```
/scratch/cqs/shengq2/R-3.5.0/bin/R --vanilla -e "options('bitmapType')" 
``` 
