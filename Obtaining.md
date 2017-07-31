Now that you've installed orchid, its time to get some data! There are two types of data required by orchid:
 1. **Mutational Data** - Information about the location of tumor variants in the genome
 2. **Annotation Data** - Information about the relevance of a given mutation 

<br/>
  

# Mutational Data  
  
Various software can call variants from tumor sequence data, most often dumping the results into a _vcf_ file. You are free to use any such file with orchid. Additionally, several consortia have begun go catalog tumor sequence data. For example, the International Cancer Genome Consortium (ICGC) has thousands of tumor variants across many tissue types. The variants are in a proprietary _ICGC format_, but orchid also supports it. Feel free to explore the ICGC data portal [here](https://dcc.icgc.org/), and when you have a set of donors, download their **simple somatic mutation** and (optionally) **copy number information** data. You may also want to download **clinical information** since this may contain important labels that you'd like to use for machine learning!  

Other data sources exist as well, including [The Cancer Genome Atlas (TCGA)](https://portal.gdc.cancer.gov/), and [Cosmic](http://cancer.sanger.ac.uk/cosmic). If obtaining data from these sources, please use the _vcf_ format.
  
## Configuring orchid to import this data
Once downloaded and extracted, orchid simply needs to know where simple somatic mutation data is located. This can be specified in the `config` file:
```groovy 
params.filename = 'simple_somatic_mutation_data.vcf'
```
Orchid will look for this file in the `/data/mutations` folder by default, so place the mutation file there or soft link it to this location. 

If you'd like to also include copy number variation (CNV) information downloaded from ICGC as a feature, you must first convert the file into a format compatible with orchid. The script `/code/etc/parse_cnv.sh` can be used for this. Simply provide the CNV file as the first argument and an output file as the second argument. For example:  

```Shell
/code/etc/parse_cnv.sh ICGC_CNV_file.tsv orchid_cnv_file.bed
``` 

Then, update orchid's `/config` file with the name of the converted file:
```groovy
params.copy_number_file = 'orchid_cnv_file.bed'
``` 
  
Again, orchid expects this file in the `/data/mutations` folder, but you can soft link it to here if you'd prefer. 

**NOTE:** The CNV data is technically processed as a special feature by orchid but is stored with mutation data and not in the feature folder. If not using CNV data, please comment out the params.copy_number_file line like so:
```groovy
//params.copy_number_file = 'orchid_cnv_file.bed'
```