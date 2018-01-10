_Tested with Ubuntu 16.04 server. If installing on a Mac, [homebrew](https://brew.sh/) must be used._
  
<br/>  

# Installing system binaries and libraries
Several system binaries are required by orchid:
* python (version 2.7)
* java (version 7+)
* mysql (version 5.7)
* bedtools
* samtools
* tabix
* pip
* git 
* unzip

The process for obtaining them will depend on your OS (Windows is not supported): 

**Ubuntu:**
```Shell
sudo apt-get update
sudo apt-get install python default-jre default-jdk bedtools samtools tabix git unzip 
sudo apt-get install mysql-client libmysqlclient-dev python-pip python-dev python-six  
```  

**Mac:**
```Shell
brew tap homebrew/science
brew install mysql@5.7 bedtools samtools tabix python python-devel git unzip 
brew tap caskroom/versions
brew cask install java8
```
<br/>  

# Getting orchid
Now you're ready to download orchid. Navigate to the directory you wish to place the code and run:

```Shell
git clone https://github.com/wittelab/orchid.git
```

and navigate to the newly created directory. 

```Shell
cd orchid
```  

<br/>  
  
# Installing required dependencies
Orchid requires a few dependencies. Here's how you get them:

## Nextflow
Nextflow is used to manage parallel workflows. This is not essential for running orchid, but it makes doing so _much_, _much_ easier. Orchid was developed with **Version 0.23.4 build 4170**.

Download and install it into the `workflow` directory  
```Shell
cd workflow
export NXF_VER='0.23.4'; curl -s https://get.nextflow.io | bash
cd ..
```  

## Python Packages, SnpEff, variant simulator, and hg19
Now that nextflow is installed, you can use it to take care of the other dependencies. If you prefer to not install nextflow, take a look at the `workflow/download.nf` script to see how to these are installed. Orchid was developed with Anaconda **Version 2** and SnpEff **Version 4.3i**.

```Shell
./workflow/nextflow run workflow/download.nf
``` 

**At this point, you can begin machine learning with orchid-ml. If you'd like to build your own database, continue with the remaining sections.**  
<br/>  

# Using MySQL locally
If you plan on running the database on the same machine that you have orchid installed, please make sure you have the MySQL server installed.
```Shell
sudo apt-get install mysql-server
```
(and create a root password)  

<br/>  

# In case any of the automatic installation fails 
_Please see_ `workflow/download.nf` _for the detailed installation script_  
  

## Python modules
Orchid requires several python libraries (version in parens), preferably installed through Anaconda 2 or pip. If the automatic installation fails (or you wish to install by hand), make sure the following python libraries are installed. `pip install [library name]` or `conda install [library name]` can be used.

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
```
  
## SnpEff
Download version **4.3i** and the **GRCh37.75** database manually. 
  
From the orchid main directory, it'll go something like this:
```
# Make the data directory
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
  
  
## hg19 data
This is found on the UCSC ftp server. Data belongs in the data/hg19 directory (feel free to softlink an existing UCSC hg19 copy here!). This is how its done:
```
mkdir -p data/hg19
cd data/hg19
# Get chromosomes
wget -t 10 -Nc -r -nd --no-parent hgdownload.cse.ucsc.edu:goldenPath/hg19/chromosomes
# Prepare reference genome file:
wget -t 10 -nc ftp://ftp.ensembl.org/pub/release-68/fasta/homo_sapiens/dna/Homo_sapiens.GRCh37.68.dna.toplevel.fa.gz
unzip Homo_sapiens.GRCh37.68.dna.toplevel.fa.gz
# Creating the reference genome
ln -sf Homo_sapiens.GRCh37.68.dna.toplevel.fa reference_genome.fa
# Index the reference
samtools faidx reference_genome.fa
```  
<br/>  
  
[Next: Obtaining Data](Obtaining)