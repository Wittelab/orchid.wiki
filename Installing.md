_Tested with Ubuntu 16.04 server. If installing on a Mac, [homebrew](https://brew.sh/) can be used by replacing `sudo apt-get install` with `brew install` for some of the installation commands_.
  
<br/>  

# Installing system libraries
Several system libraries are required by orchid. Let's get them now:

```Shell
sudo apt-get update
sudo apt-get install mysql-client bedtools samtools tabix python-pip python-dev libmysqlclient-dev git unzip 
```  
  
<br/>  

# Getting orchid
Now you're ready to download orchid. Navigate to the directory you wish to place the code and run:

```Shell
git clone https://github.com/wittelab/orchid.git
```

and navigate to the newly created directory. 

**At this point, all you need are the required python modules to begin machine learning. See the Anaconda/Python modules section below. If you'd like to build your own database, continue with the remaining sections.**

```Shell
cd orchid
```  
  
<br/>  
  
# Installing required dependencies
Orchid requires a few dependencies. Here's how you get them:

## Java 7 or 8
Nextflow and SnpEff require Java, but you may already have it installed. To check you can type:

```Shell
which java
``` 

If nothing shows up, you need to get it:  
  
```Shell
sudo apt-get install default-jre default-jdk
```  

## Nextflow
Nextflow is used to manage parallel workflows. This is not essential for running orchid, but it makes doing so _much_, _much_ easier. Orchid was developed with **Version 0.23.4 build 4170**.

Download and install it into the `workflow` directory  
```Shell
cd workflow
export NXF_VER='0.23.4'; curl -s https://get.nextflow.io | bash
cd ..
```  

## Anaconda2 and SnpEff
Now that nextflow is installed, you can use it to take care of the other dependencies. If you prefer to not install nextflow, take a look at the `workflow/download.nf` script to see how to these are installed. Orchid was developed with Anaconda **Version 2** and SnpEff **Version 4.3i**.

```Shell
./workflow/nextflow run workflow/download.nf
``` 

  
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
  

## Anaconda/Python modules
Orchid requires several python libraries, preferably installed through Anaconda2. If the automatic Anaconda2 installation fails (or you wish to install by hand), make sure the following python libraries are installed. `pip install [library name]` is a good alternative to Anaconda2 if you'd prefer not to use it.

```
IPython 
numpy  
pandas 
seaborn  
matplotlib 
scikit-learn
scipy 
dill
category_encoders
python-snappy
mysql-connector-python
mysql-python
memsql
restkit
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