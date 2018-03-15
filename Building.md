# Preparing the database
At this point you should have downloaded and configured the mutational and feature data, and you're almost ready to build the database used for machine learning. The final step is to tell orchid about the database. This can be done with the following lines in the orchid `/config` file:

```groovy
params.datatag                 = 'database_name'       // The name of the database to be populated

params.database_ip             = 'servername@domain'   // The URL of the database which to write data
params.database_username       = 'orchid'              // The username to access the created database
params.database_password       = 'orchid'              // The password to access the created database
```

The first parameter is name of the database and the second is the IP address of hosting machine. If using the same machine that orchid is running on, this is `localhost`. In this scenario, you should also have a database system installed on the machine.

>**TIP:** Installing MySQL on Ubuntu should be as simple as:
>```Shell
>sudo apt-get install mysql-server
>``` 

For the `username` and `password`, this can be anything, but be sure to make note of this as it will be needed later. 

>**NOTE:** If using MemSQL, you may have to manually create an account for the orchid database:
>```
>mysql -u root -h [ip_address] -P [port] --prompt="memsql> ";
>```
>```SQL
>GRANT ALL ON *.* TO 'orchid'@'%' IDENTIFIED BY 'orchid_flower';
>```
> Be sure to replace `[ip_address]`, `[port]`, and `orchid` username and password with their proper values.

Internally, orchid will use a SQL connection string to represent the database. This string is also how you will access the database with `orchid_ml`, orchid's machine learning library. The string is formatted like this:
```SQL
mysql://[username]:[password]@[IP]:[port]/[database]
```

<br/>  

# Populating the database with orchid-db
Now we're ready to populate the database with Nextflow. This can take several hours depending on the size of your data. To begin the process, type the following command on the command line in the root orchid folder:
```Shell
./make_database.sh
```

You should see Nextflow run a series of scripts to reset, populate, and annotate mutations, all of which is done in parallel. When finished, it should report the run time and return to the command prompt. You're then ready to begin machine learning!

>**TIP:** When creating a database, its often helpful to append a date stamp (e.g., __20170630_) so that you can use and keep track of different versions of tumor/feature data.  
<br/>  

# Creating KEGG tables
Orchid includes [KEGG](http://www.genome.jp/kegg/pathway.html) cancer pathway mutation annotation as a potential  feature though it's disabled by default. It can be enabled by modifying the following line in `/config`:
```groovy
params.use_kegg = true
```
You can then run `./make_database.sh` as above. This feature is populated as a database import once the local kegg database has been generated, which orchid will do for you on the first run of `make_database.sh`. This process, however, can take a _very_ long time since it queries KEGG's rest API for each cancer gene pathway. Once done, these tables are cached for future database builds, so this step is much much faster. 
>**NOTE:** Please be respectful of KEGG's copyright and licensing; data generated from these tables can only be used for non-commercial/academic purposes. If you run orchid's code, you must agree to respect all data copyrights and software licenses (see repository LICENSE file) for orchid dependencies that you use. Orchid itself is released under an MIT license, essentially meaning you can do anything you wish with it as long as you include the LICENSE notice text in derived code (i.e. credit our work). 
<br/> 

[Next: Generating Machine Learning Models](Learning)