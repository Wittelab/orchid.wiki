_Tested with Ubuntu 16.04 server. If installing on a Mac, [homebrew](https://brew.sh/) can be used by replacing `sudo apt-get install` with `brew install` for the most part_.

# Installing git
orchid is kept in a code versioning system called git. To use it, you must first install git on your local machine.  

```
sudo apt-get install git
```  

That's it!

# Getting orchid
Now you're ready to download orchid. Navigate to the directory you wish to place the code and run:

```
git clone https://github.com:wittelab/orchid.git
```

and navigate to the newly created directory

```
cd orchid
```  

# Installing required dependencies
Orchid requires a few dependencies. Here's how you get them:

## Java 7 or 8
Nextflow and SnpEff require Java, but you may already have it installed. To check you can type:

```
which java
``` 

If nothing shows up, you need to get it:  
  
```
sudo apt-get install default-jre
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
Now that nextflow is installed, you can use it to take care of the other dependencies. If you prefer to not install nextflow, take a look in the `workflow/download.nf` script to see how to these dependencies are installed.

```
./workflow/nextflow run workflow/download.nf
``` 




