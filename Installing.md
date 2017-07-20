_Tested with Ubuntu 16.04 server. If installing on a Mac, [homebrew](https://brew.sh/) can be used by replacing `sudo apt-get install` with `brew install` for most of the installation commands_.
  
<br/>  

# Installing system libraries
Several system libraries are required by orchid. Let's get them now

```
sudo apt-get update
sudo apt-get install mysql-client bedtools samtools tabix python-pip python-dev libmysqlclient-dev git unzip 
```  
  
<br/>  

# Getting orchid
Now you're ready to download orchid. Navigate to the directory you wish to place the code and run:

```
git clone https://github.com/Wittelab/orchid.git
```

and navigate to the newly created directory

```
cd orchid
```  
  
<br/>  
  
# Installing required dependencies
Orchid requires a few dependencies. Here's how you get them:

## Java 7 or 8
Nextflow and SnpEff require Java, but you may already have it installed. To check you can type:

```
which java
``` 

If nothing shows up, you need to get it:  
  
```
sudo apt-get install default-jre default-jdk
```  

## Nextflow
Nextflow is used to manage parallel workflows. This is not essential for running orchid, but it makes doing so _much_, _much_ easier. Orchid was developed with **Version 0.23.4 build 4170**.

Download and install it into the `workflow` directory  
```
cd workflow
export NXF_VER='0.23.4'; curl -s https://get.nextflow.io | bash
cd ..
```  

## Anaconda2 and SnpEff
Now that nextflow is installed, you can use it to take care of the other dependencies. If you prefer to not install nextflow, take a look at the `workflow/download.nf` script to see how to these are installed.

```
./workflow/nextflow run workflow/download.nf
``` 
  
<br/>  

# In case any of the automatic downloads fail 
_Please see_ `workflow/download.nf` _for installation details_  

<br/>  

## Anaconda/Python modules
If the automatic anaconda install fails, make sure the following libraries are installed. It is highly recommended to use anaconda for this, or if not possible, pip.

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
```
  
## SnpEff
Download version **3.6** and the **GRCh37.68** database manually. Then update `config`, replacing `env.SNPEFF_CODE_DIR` with the correct path.  
  
From the orchid main directory, it'll go something like this:
```
mkdir -p code/external/snpEff
cd code/external/snpEff
wget -t 10 -Nc https://sourceforge.net/projects/snpeff/files/snpEff_v3_6_core.zip
unzip snpEff_v3_6_core.zip
rm snpEff_v3_6_core.zip
cd snpEff
# Change the data directory to the new location
sed -i -e "s|./data/|code/external/snpEff/|" snpEff.config
# Download the GRCh37 annotation database for snpEff
java -jar snpEff.jar download -v GRCh37.68
```
Then update the `snpEff.config` file, replacing ./data/ with the location of the snpEff directory.  
  
  
## hg19 data
This is found on the UCSC ftp server. Data belongs in the data/hg19 directory (feel free to softlink an existing UCSC hg19 copy here!). This is how its done:
```
mkdir -p $HG19_DIR
cd $HG19_DIR
wget -t 10 -Nc -r -nd --no-parent hgdownload.cse.ucsc.edu:goldenPath/hg19/chromosomes
# Prepare reference genome file:
wget -t 10 -nc ftp://ftp.ensembl.org/pub/release-68/fasta/homo_sapiens/dna/Homo_sapiens.GRCh37.68.dna.toplevel.fa.gz
gunzip Homo_sapiens.GRCh37.68.dna.toplevel.fa.gz || true
# Creating the reference genome
ln -sf Homo_sapiens.GRCh37.68.dna.toplevel.fa reference_genome.fa
# Index the reference
samtools faidx reference_genome.fa
```