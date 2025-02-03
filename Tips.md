# Table of Contents

- [Table of Contents](#table-of-contents)
- [Cloud](#cloud)
  - [GCP wdl failed: validating pipeline: zones and regions cannot be specified together](#gcp-wdl-failed-validating-pipeline-zones-and-regions-cannot-be-specified-together)
- [Visualization](#visualization)
  - [Add labels to combined ggplot2 images](#add-labels-to-combined-ggplot2-images)
- [Linux](#linux)
  - [Use dynamic location of perl/python](#use-dynamic-location-of-perlpython)
  - [Use lftp to download VANTAGE data](#use-lftp-to-download-vantage-data)
  - [Share folder to another people](#share-folder-to-another-people)
  - [cd into a directory with this name "-2" (starting with the hyphen)](#cd-into-a-directory-with-this-name--2-starting-with-the-hyphen)
  - ['PosixPath' object has no attribute 'read_text'](#posixpath-object-has-no-attribute-read_text)
  - [Create temp folder](#create-temp-folder)
  - [Find all R packages](#find-all-r-packages)
- [Bioinformatics](#bioinformatics)
  - [Download public SRA data](#download-public-sra-data)
  - [Fastq-dump error on restricted SRA files](#fastq-dump-error-on-restricted-sra-files)
  - [Use gsea command line in windows](#use-gsea-command-line-in-windows)
  - [One line for fastq to fasta](#one-line-for-fastq-to-fasta)
  - [Low coverage WGS, GLIMPSE, Nature Genetics]
- [Container](#container)
  - [Set no interactive in Dockerfile](#set-no-interactive-in-dockerfile)
  - [Move docker image location in window 10](#move-docker-image-location-in-window-10)
  - [Install singularity in WSL](#install-singularity-in-wsl)
  - [Install docker in WSL](#install-docker-in-wsl)
  - [Install automake and autoconf](#install-automake-and-autoconf)
- [R](#r)
  - [Upgrade packages after install new R](#upgrade-packages-after-install-new-r)
  - [Install R into local folder](#install-r-into-local-folder)
  - [Using RStudio in ACCRE](#using-rstudio-in-accre)
  - [Debug R in Visual Studio Code](#debug-r-in-visual-studio-code)
  - [Generate document for R package](#generate-document-for-r-package)
  - [R X11 vsc](#r-x11-vsc)
- [WSL](#wsl)
  - [Upgrade R version on WSL](#upgrade-r-version-on-wsl)
  - [Use bbcp to transfer between WSL and ACCRE](#use-bbcp-to-transfer-between-wsl-and-accre)
  - [Mount windows network drives in WSL](#mount-windows-network-drives-in-wsl)
  - [Move docker desktop data out of system drive](#move-docker-desktop-data-out-of-system-drive)
- [Windows](#windows)
  - [Mapping network drive with another user](#mapping-network-drive-with-another-user)


<hr>

# Cloud

## GCP wdl failed: validating pipeline: zones and regions cannot be specified together

Running wdl failed:

validating pipeline: zones and regions cannot be specified together

https://github.com/google/deepvariant/issues/96

```bash
gcloud config set compute/region ""
```

<hr>

# Visualization

## Add labels to combined ggplot2 images

```R
grid.arrange(g2a, g2b, g2c, g2d, nrow = 2)
grid.text(label = c("A","B","C", "D"), 
          x = c(0.004, 0.5004, 0.004, 0.5004),
          y = c(0.97, 0.97, 0.47, 0.47), 
          just = c(0,0), 
          gp = gpar(col = "black", cex = 3, fontface = "bold", fontfamily = "serif"))
```

<hr>

# Linux

## Use dynamic location of perl/python

After module load perl, the actual perl location may not be /usr/bin/perl. The script with following header may not work well.

```bash
#!/usr/bin/perl
```

We can replace it with following line to force it to use actual perl.

```bash
#!/usr/bin/env perl
```

<hr>

## Use lftp to download VANTAGE data

Set lftp option to ignore the "Certificate verification: Not trusted" error

```bash
echo "set ssl:verify-certificate false ">> ~/.lftprc
```

Connect vantage server and input the password (assume username is Vickers_3385)

```bash
lftp Vickers_3385@shredder.file.vumc.org
```

Download files

```bash
mget *
```

mget can't download folders. Can also use mirror instead.

```bash
mirror --ignore-time
```

Quit lftp
```bash
quit
```

or use duck
```bash
duck --download ftps://shredder.file.vumc.org/ . -u Stein_6130 -p PASSWORD -e compare
```

<hr>

## Share folder to another people

Share whole folder with another user.

```bash
setfacl -m u:zhaos:rwx test_permission/

getfacl test_permission/

setfacl -R -m g:test_group:rwx test_permission/

getfacl test_permission/
```

Share sub folder with another user but not parent folder. You will need to assign execution permission to the user on parent folder but read+execution permission on sub-folder.

```bash
setfacl -m u:zhaos:--x parent_folder/
setfacl -R -m u:zhaos:r-x parent_folder/sub_folder

setfacl -m g:test_group:--x test_permission/
setfacl -R -m g:test_group:r-x parent_folder/sub_folder

getfacl parent_folder/
getfacl parent_folder/sub_folder
```

<hr>

## cd into a directory with this name "-2" (starting with the hyphen)

https://serverfault.com/questions/462739/how-to-cd-into-a-directory-with-this-name-2-starting-with-the-hyphen

```bash
cd -- -2
```

<hr>

## 'PosixPath' object has no attribute 'read_text'

When I tried to run caper to perform encode pipeline, it threw exception:

AttributeError: 'PosixPath' object has no attribute 'read_text'

After some research, I believed that I installed wrong pathlib library in my own python 3.7 library folder. Using default pathlib library should be enough. So, I uninstalled the pathlib and everything went fine.

```bash
pip3 uninstall pathlib
```

## Create temp folder

```bash
tmp_dir=$(mktemp -d -t ci-$(date +%Y-%m-%d-%H-%M-%S)-XXXXXXXXXX)
```

## Find all R packages

```bash
grep --include=\*.{r,Rmd} -r . -e 'library(' | cut -d ':' -f 2 | grep -v '^#' | sed 's/ //g' | sed 's/"//g' | sed $'s/\r$//' | sort | uniq
```

# Bioinformatics

## Download public SRA data

Visit following website to get download scripts and run it at ACCRE.

https://ewels.github.io/sra-explorer/

<hr>

## Fastq-dump error on restricted SRA files 

If you set /scratch/cqs/shengq2/jennifer/data as root and download the restricted SRA file to subfolder sra using prefetch, you have to perform fastq-dump under the root folder. Otherwise, fastq-dump will throw exception: the path cannot be opened as database or table.

```bash
my $config = performRNASeq_gatk_b37( $def, 0 );

#since we are working with restricted data, we have to perform fastq-dump inside of project root folder. 
#here the root folder is /scratch/cqs/shengq2/jennifer/data
$config->{sra2fastq}{target_dir} = "/scratch/cqs/shengq2/jennifer/data/sra2fastq";

performConfig($config);
```

<hr>

## Use gsea command line in windows

* Download gsea from https://www.gsea-msigdb.org/gsea/index.jsp
* Choose "GSEA v4.1.0 for Windows", download and install to folder such as C:\tools\GSEA_4.1.0
* Add C:\tools\GSEA_4.1.0 into your PATH

* **modify gsea-cli.bat**, the result should be look like:

```bash
cd C:\Tools\GSEA_4.1.0

C:\Tools\GSEA_4.1.0\jdk-11\bin\javaw -showversion --module-path=modules -Xmx4g -Djava.awt.headless=true @gsea.args --patch-module=jide.common=lib\jide-components-3.7.4.jar;lib\jide-dock-3.7.4.jar;lib\jide-grids-3.7.4.jar --module=org.gsea_msigdb.gsea/xapps.gsea.CLI  %*
```

rather than

```bash
start %JAVA_CMD% -showversion --module-path=%BatchPath%\modules
```

* If you are using RStudio to call GSEA, since the path has been changed, you will need to **RESTART RStudio**.

<hr>

## One line for fastq to fasta

```bash
zcat IP_WT.fastq.gz | paste - - - - | cut -f 1,2 | sed 's/^@/>/' | tr "\t" "\n" > file.fa
```

<hr>

# Container

## Set no interactive in Dockerfile

When I was installing R in Docker/ubuntu18.04, it ran into waiting model. 

```
Configuring tzdata
------------------

Please select the geographic area in which you live. Subsequent configuration
questions will narrow this down by presenting a list of cities, representing
the time zones in which they are located.

 1. Africa      4. Australia  7. Atlantic  10. Pacific  13. Etc
 2. America     5. Arctic     8. Europe    11. SystemV
 3. Antarctica  6. Asia       9. Indian    12. US
Geographic area: 
```

We need to disable the interactive mode first.

```docker
ARG DEBIAN_FRONTEND=noninteractive
```

## Move docker image location in window 10

In Windows 10,
```
Stop docker etc
Type “Hyper-V Manager” in task-bar search box and run it.
Select your PC in the left hand pane (Mine is called DESKTOP-CBP**)
Right click on the correct virtual machine (Mine is called MobyLinuxVM)
Select “Turn off” (If it is running)
Right click on it again and select “Move”
Follow the prompts

in docker desktop context menu --> settings --> Advanced --> Disk image location,
before restarting otherwise it creates one again in C: drive.
```

If you have issue with setting disk image location in docker desktop, move the old image to other place, change disk image location, close docker desktop, move the old image back, restart docker desktop.

<hr>

## Install singularity in WSL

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

<hr>

## Install docker in WSL

Install wsl:

https://docs.microsoft.com/en-us/windows/wsl/install-win10

Install docker:

https://nickjanetakis.com/blog/setting-up-docker-for-windows-and-wsl-to-work-flawlessly

In wsl, run command before you push docker image to docker hub.

```
docker login
```

## Install automake and autoconf

```bash
wget http://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz 
tar xf autoconf*
cd autoconf-2.69
sh configure --prefix /data/cqs/softwares/local
make install
cd ..

wget http://ftp.gnu.org/gnu/automake/automake-1.15.tar.gz
tar xf automake*
cd automake-1.15
sh configure --prefix /data/cqs/softwares/local
make install
cd ..

wget http://mirror.jre655.com/GNU/libtool/libtool-2.4.6.tar.gz
tar xf libtool*
cd libtool-2.4.6
sh configure --prefix /data/cqs/softwares/local
make install
cd ..
```

<hr>

# R

## Upgrade packages after install new R

* Rename old library folder to Rlibrary_old

* List all packaged installed then install new packages to new folder by BioConductor
```R
oldpkgs=rownames(installed.packages(lib.loc="/data/h_vangard_1/shengq2/rlib4.1"))
new.lib.loc="/data/h_vangard_1/shengq2/rlib4.2"

if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager",lib=new.lib.loc)

newpkgs=rownames(installed.packages(lib.loc=new.lib.loc))
misspkgs=oldpkgs[!(oldpkgs %in% newpkgs)]

for(oldpkg in misspkgs){
  newpkgs=rownames(installed.packages(lib.loc=new.lib.loc))
  if(!(oldpkg %in% newpkgs)){
    BiocManager::install(oldpkg,lib=new.lib.loc)
  }
}

```

<hr>

## Install R into local folder

* Make sure a few packages are available. In our cluster system, I load them by:

```bash
module load GCC/10.2.0
module load X11/.20201008
module load cairo/.1.16.0
module load libreadline/.8.0
module load PCRE2/.10.35
module load XZ/.5.2.5
module load OpenBLAS/0.3.12
```
* Install jpeg

Even I loaded the jpeg module, after install R successfully, it cannot generate png file successfully. The error is:
libjpeg.so.9: cannot open shared object file: No such file or directory. So we will need to install jpeg library manually.

```bash
wget https://www.ijg.org/files/jpegsrc.v9e.tar.gz
tar -xzvf jpegsrc.v9e.tar.gz
cd jpeg
cd jpeg-9e/
./configure --prefix=/data/cqs/softwares/local/
make
make install
```

* Prepare R
```bash
RVER="4.2.0"
wget https://cloud.r-project.org/src/base/R-4/R-${RVER}.tar.gz
tar -xzvf  R-${RVER}.tar.gz
cd R-${RVER}
./configure --with-ICU --with-jpeglib --with-libpng --with-lapack --with-blas --with-tcltk --with-recommended-packages --enable-R-profiling --enable-memory-profiling --with-cairo --prefix=/data/cqs/softwares/R-4.2.0 LDFLAGS="-I/data/cqs/softwares/local/include -L/data/cqs/softwares/local/lib -fPIC" --enable-R-static-lib
make
make install
```

* Check if "cario" has been default bitmapType
```bash
/scratch/cqs/shengq2/R-4.2.0/bin/R --vanilla -e "options('bitmapType')" 
``` 

<hr>

## Using RStudio in ACCRE

ACCRE has its own RStudio server service at https://portal.accre.vanderbilt.edu/pun/sys/dashboard/. It is very easy to set up and use. However, it doesn't have a R 4.0 version at this time and has some other minor issues. We can set up and use a RStudio image in ACCRE (for example, cqs1) by ourselves.

Follow information here: https://divingintogeneticsandgenomics.rbind.io/post/run-rstudio-server-with-singularity-on-hpc/  

Let's use the code under my folder as an example and you may need to change /scratch/cqs/zhaos/temp to your folder:

```bash
ROOT_DIR=/scratch/cqs/shengq2/temp/

cd $ROOT_DIR
mkdir -p tmp
mkdir -p run
mkdir -p lib
mkdir -p home


singularity exec -H ${ROOT_DIR}/home \
  --bind=/scratch/,/data,${ROOT_DIR}/run:/var/run/rstudio-server,${ROOT_DIR}/lib:/var/lib/rstudio-server,${ROOT_DIR}/tmp:/tmp/rstudio-server \
  /data/cqs/softwares/singularity/rstudio.4.2.2.sif \
  env PASSWORD='xyz' RSTUDIO_SESSION_TIMEOUT='0' \
  rserver --auth-none=0 --auth-pam-helper-path=pam-helper --www-address=127.0.0.1 --www-port=8787 --server-user YOUR_ACCRE_USERID

```

Then you will need open a SSH tunnel at your local computer:
```bash
ssh -Nf -l YOUR_ACCRE_USERID -L 8787:localhost:8787 cqs1.accre.vanderbilt.edu
```

You will need to input your ACCRE password.

Now open http://localhost:8787 in web browser and use your YOUR_ACCRE_USERID as user name and xyz as password to log in.

## Debug R in Visual Studio Code

https://github.com/ManuelHentschel/VSCode-R-Debugger

Visual studio code is a very powerful IDE. I recommend it to every member in our group. In order to debug R code, please follow those steps:

1) Install R package vscDebugger

```R
BiocManager::install(c('R6', 'jsonlite'))
BiocManager::install('ManuelHentschel/vscDebugger')
```

2) Install extension R Debugger

3) Select R Debugger as debugger and run the file

## Generate document for R package

```R
library(devtools);document()
```
## R X11 vsc

1) setup vsc .ssh config

```
Host cqs4.accre.vanderbilt.edu
  HostName cqs4.accre.vanderbilt.edu
  User shengq2
  IdentityFile \XXXXXX\id_rsa
  ForwardAgent yes
  ForwardX11 yes
  ForwardX11Trusted yes  
```

2) install VcXsrv, start VcXsrv

3) Add variable DISPLAY=localhost:0.0 in windows

4) If R in VSC doesn't recognize the X11 (running X11 function will complain DISPLAY is ""), create .Rprofile in your home folder of remote server with following line. Change "11.0" to whatever it works in terminal (test by running xclock, if it works, echo $DISPLAY to get worked one).

```
Sys.setenv(DISPLAY="localhost:11.0")
```

## Use R in singularity for VSC

Save the following script as R and put into your path. Replace $mybinds to your binding paths.

--env DISPLAY="localhost:11.0" is essential for display figure in your local computer through X11.

```
#!/bin/bash

source /data/cqs/softwares/cqsperl/scripts/binds.sh

rimg=/data/cqs/softwares/singularity/cqs_bioconductor.3_19_R_4_4_1.20250122.sif

rver=$(singularity exec -c -e -B $mybinds $rimg R --version | awk 'NR==1{match($3, /^[0-9]+\.[0-9]+/, v); print v[0]}')

rlib=/nobackup/h_cqs/rlibs_$rver/$USER

mkdir -p $rlib

singularity exec -c -e -B $mybinds --pwd $(pwd) \
    --env R_LIBS="$rlib" \
    --env DISPLAY="localhost:11.0" \
    $rimg R "$@"
```

# WSL

## Upgrade R version on WSL

https://stackoverflow.com/questions/54174037/how-to-upgrade-r-version-on-wsl

```bash
sudo sh -c 'echo "deb https://cloud.r-project.org/bin/linux/ubuntu xenial-cran35/" >> /etc/apt/sources.list'
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo apt-get update
sudo apt-get install --only-upgrade r-base
```

<hr>

## Use bbcp to transfer between WSL and ACCRE

pull data from accre to local

```bash
bbcp -f -z shengq2@cqs3.accre.vanderbilt.edu:/scratch/cqs/softwares/singularity/cqs-rnaseq.simg cqs-rnaseq.simg
```

push data from local to accre

```bash
bbcp -f -w 4m --port 5031 -s 16 cqs-rnaseq.simg shengq2@cqs3.accre.vanderbilt.edu:/scratch/cqs/softwares/singularity
```

<hr>

## Mount windows network drives in WSL

https://www.public-health.uiowa.edu/it/support/kb48568/

Mount Drives in a Persistent Manner
Ensure the folder exists for the mount target (e.g. /mnt/m)
Open /etc/fstab and add a line such as the following:

```bash
M: /mnt/m drvfs defaults 0 0
```

Reload the fstab file with sudo mount -a

<hr>

## Move docker desktop data out of system drive

https://dev.to/kimcuonthenet/move-docker-desktop-data-distro-out-of-system-drive-4cg2

# Windows

## Mapping network drive with another user

```
net use I: \\vu1file.it.vanderbilt.edu\mpb\Hasty-temp /USER:vanderbilt\shengq1 PASSWORD /PERSISTENT:YES
```
