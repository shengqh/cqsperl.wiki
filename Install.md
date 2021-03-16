## Install bedtools

```
cd /data/cqs/softwares/local/bin
wget https://github.com/arq5x/bedtools2/releases/download/v2.30.0/bedtools.static.binary
mv bedtools.static.binary bedtools
chmod 755 bedtools
```

## Install samtools

```
cd /scratch/cqs/shengq2/source
git clone https://github.com/samtools/htslib.git
cd htslib
git submodule update --init --recursive
make 
make prefix=/data/cqs/softwares/local/ install
cd ..

git clone https://github.com/samtools/samtools.git
cd samtools 
make 
make prefix=/data/cqs/softwares/local/ install
cd ..
```

## Install gdk-pixbuf

```
cd /scratch/cqs/shengq2/source
wget https://download.gnome.org/sources/gdk-pixbuf/2.42/gdk-pixbuf-2.42.2.tar.xz
tar xvf gdk-pixbuf-2.42.2.tar.xz

```

## install librsvg

```
module load cairo/.1.16.0
```
