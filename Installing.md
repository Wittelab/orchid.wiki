_Tested with Ubuntu 16.04 server. At minimum, a 3.0Ghz multi-core 64-bit machine with 16Gb of RAM is recommended, but a machine with 4Gb will suffice. A full installation requires ~50Gb of hard drive space, but machine learning only requires about <100Mb. If installing on a Mac, [homebrew](https://brew.sh/) must be used. This entire process should take less than 30 minutes._  
#### Orchid can now be run as a docker container! Please see the [Docker setup instructions](Docker) for an easier installation process.
  
<br/>  

# Installing System Requirements
_Starting from a fresh Ubuntu installation, this section takes about 2 minutes._  
Several system binaries are required by orchid:
* python (version 2.7)
* mysql (version 5.7)
* pip
* git 
* unzip

The process for obtaining them will depend on your OS (Windows is not supported): 

**Ubuntu:**
```Shell
sudo apt-get update
sudo apt-get install python git unzip 
sudo apt-get install mysql-client libmysqlclient-dev
sudo apt-get install python-pip python-dev python-six  
```  

**Mac:**  
Requires Mac's [homebrew](https://brew.sh/) command line package management system. If you don't have it, you can install with: 
```Shell 
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Once that's done, you can use brew to install all required packages:
```Shell
brew install python git unzip mysql mysql-connector-c
```
<br/>  

# Installing Orchid
_This section takes about 30 seconds._  
Now you're ready to download orchid. Navigate to the directory you wish to place the code and run:

```Shell
git clone https://github.com/wittelab/orchid.git
```

and navigate to the newly created directory. 

```Shell
cd orchid
```  

<br/>  

# Installing Machine Learning Requirements (orchid-ml)
_This section takes <1 minute._  
Finally, install python packages required for machine learning:
```Shell
pip install -r requirements.txt --user
```

<br/>  

**At this point, you can [begin machine learning](Learning) with orchid-ml. If you'd like to build your own database, continue with the remaining sections.**  

<br/>  

  
# __Optional__: Installing Database Requirements (orchid-db) 
Orchid requires a few more dependencies if you'd like to build your own database. Here's how you get them:
<br/>  

## Additional System Libraries
_This section takes <1 minute._  
Several additional system binaries are required by orchid-db:
* java (version 7+)
* bedtools
* bedops
* samtools
* tabix

The process for obtaining them will depend on your OS (Windows is not supported): 

**Ubuntu:**
```Shell
sudo apt-get install default-jre default-jdk bedtools samtools tabix
wget https://github.com/bedops/bedops/releases/download/v2.4.26/bedops_linux_x86_64-v2.4.26.tar.bz2
tar jxvf bedops_linux_x86_64-v2.4.26.tar.bz2
sudo mv bin/* /usr/local/bin
rmdir bin
rm bedops_linux_x86_64-v2.4.26.tar.bz2
```  

**Mac:**  
```Shell
brew install bedtools bedops samtools htslib
```
Mac users will also need to visit the oracle website [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) to download and install Java 7, 8, or 9 if it's not already installed. 

## Nextflow
_This section takes <1 minute._  
Nextflow is used to manage parallel workflows. This is not essential for running orchid, but it makes doing so _much_, _much_ easier. Orchid was developed with **Version 0.26.0**.

Download and install it into the `workflow` directory  
```Shell
cd workflow
export NXF_VER='0.26.0'; curl -s https://get.nextflow.io | bash
cd ..
```  

>For future versions of Java, you may get an error when installing nextflow. You can attempt to fix this by switching to the latest version of nextflow by removing 
>`export NXF_VER='0.26.0';` from the command above. This is only recommended if nextflow will not install, however!

## SnpEff, the Variant Simulator, and hg19
_This section takes about 15 minutes._  
Now that nextflow is installed, you can use it to take care of the other dependencies. If you prefer to not install nextflow, take a look at the `workflow/download.nf` script to see how to these are installed. Orchid was developed with Anaconda **Version 2** and SnpEff **Version 4.3i**.

```Shell
./workflow/nextflow run workflow/download.nf
``` 

## Using MySQL locally
_This section takes about 2 minutes._  
If you plan on running the database on the same machine that you have orchid installed, please make sure you have the MySQL server installed.  
<br/> 
**Ubuntu:**
```Shell
sudo apt-get install mysql-server 
```  

**Mac:**
```Shell
brew install mysql 
```    
  
Orchid will attempt to create a user for orchid tables using the root account with a blank password. Alternatively, you can create one manually by:
```Shell
sudo mysql
```
```SQL
CREATE USER 'orchid'@'localhost' IDENTIFIED BY 'orchid_flower';
GRANT ALL PRIVILEGES ON *.* TO 'orchid'@'localhost';
FLUSH PRIVILEGES;
SET GLOBAL sql_mode='NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION';
SET GLOBAL connect_timeout = 600;
SET GLOBAL lock_wait_timeout = 600;
SET GLOBAL max_allowed_packet = 500000000;
quit;
```
[Variations](https://stackoverflow.com/questions/2950054/let-mysql-users-create-databases-but-allow-access-to-only-their-own-databases) of this are also possible if you'd prefer not to give full grant permissions to orchid, but the database credentials subsequently specified in the `config` file should allow for the creation of new databases.  

At this point, you can begin [building](Building) a database with orchid-db. If you're having any issues with the installation, continue to the next section. 

<br/>  

# Issues with Installing
If there are any issues with installation, you may need to download source code and compile it yourself. Please see the documentation for whatever package you're having trouble with. For issues getting SnpEff, the variant simulator, or hg19, please see_ `workflow/download.nf` _for the installation script, which contains most of the commands you'll need (described below).
  

### Python modules
Orchid requires several python libraries (version in parens), preferably installed through Anaconda 2 or pip. If the automatic installation fails (or you wish to install these by hand), make sure the following python libraries are installed. `pip install [library name]` or `conda install [library name]` can be used.

* ipython                (5.4.1)
* jupyter                (1.0.0)
* numpy                  (1.11.3)
* pandas                 (0.20.3)
* seaborn                (0.8)
* matplotlib             (2.1.0)
* scikit-learn           (0.19.0)
* scipy                  (0.19.1)
* dill                   (0.2.6)
* category-encoders      (1.2.3)
* mysql-connector-python (2.0.4)
* MySQL-python           (1.2.5)
* memsql                 (2.15.0)
* restkit                (4.2.2)

### SnpEff
Download version **4.3i** and the **GRCh37.75** database manually. 
  
From the orchid main directory, it'll go something like this:
#### Make the data directory
```Shell
cd code 
mkdir -p external
cd external
wget -t 10 -Nc https://sourceforge.net/projects/snpeff/files/snpEff_v4_3i_core.zip
unzip snpEff_v4_3i_core.zip
cd snpEff
mkdir -p data
cd data
wget http://downloads.sourceforge.net/project/snpeff/databases/v4_3/snpEff_v4_3_GRCh37.75.zip
unzip snpEff_v4_3_GRCh37.75.zip
```
  
   
### hg19 data
This is found on the UCSC ftp server. Data belongs in the data/hg19 directory (feel free to softlink an existing UCSC hg19 copy here!). This is how its done:
```Shell
mkdir -p data/hg19
cd data/hg19
```
### Get chromosomes
```Shell
wget -t 10 -Nc -r -nd --no-parent hgdownload.cse.ucsc.edu:goldenPath/hg19/chromosomes
```
### Prepare reference genome file:
```Shell
wget -t 10 -nc ftp://ftp.ensembl.org/pub/release-68/fasta/homo_sapiens/dna/Homo_sapiens.GRCh37.68.dna.toplevel.fa.gz
unzip Homo_sapiens.GRCh37.68.dna.toplevel.fa.gz
```
### Creating the reference genome
```Shell
ln -sf Homo_sapiens.GRCh37.68.dna.toplevel.fa reference_genome.fa
```

### Index the reference
```Shell
samtools faidx reference_genome.fa
```
<br/>  

[Next: Obtaining Data](Obtaining)