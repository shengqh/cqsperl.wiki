Four libraries are required to install singularity.

```
sudo apt-get install -y autotools-dev
sudo apt-get install -y automake
sudo apt-get install -y libtool
sudo apt-get install -y libarchive-dev
```

Install signularity from source:

```
git clone https://github.com/sylabs/singularity.git
cd singularity
git fetch --all
git checkout 2.6.1
./autogen.sh
./configure --prefix=/usr/local
make
sudo make install
```