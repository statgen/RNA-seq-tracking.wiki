## Location

The Omics data progress report has a set of backend command line tools that are located in `nhlbi:/var/www/omics/admin` directory, which provide a secure environment to process source data into the database. 

```
ssh nhlbi.sph.umich.edu
nhlbi: cd /var/www/omics/admin
```
 
## Permissions: 

For better protection, not everyone who has the access to the `nhlbi` machine automatically gains the permission to run these command line tools. Instead, an array of allowed users is maintained in the config file `/var/www/config.php`. To grant permission, we will need to add the user's cluster username to the "OMICS_ADMIN_USERS" constant array defined in the config file. 

```
//omics whitelist for the admin command line tools located in /var/www/omics/admin/
define("OMICS_ADMIN_USERS", serialize(
  array (
    'username1', //eg. kevinwli
    'username2',
    'username3'
  )
 )
);
```

## Types of source data files

SO far there are 4 different types of source data files for processing, including

1. The `init` files (file name example: `TOPMed_Burchard.init.tsv`), which contain samples' identifying information.
2. The `metrics` files (such as `TOPMed_Burchard_P4.RNASeQCv2.3.4_metrics.tsv`), which provide individual level QC results. 
3. The `lookup` files, which we currently do not load them into database since the same information is contained in the `init` files.
4. The `summary` table, which summaries total samples received from different studies/centers as well as data types.  

## The master list of source data files

A list of the source data files is maintained in the **`file_queue`** table, which plays an important role of tracking all data files we processed. In order for the source data to be processed into the database, the first step is to create an entry of each source data file in the master file list using the command below

* **The `filequeue` tool usage**
```
nhlbi:/var/www/omics/admin> php filequeue.php --help

Usage:
  command [options] [arguments]
Options:
  -h, --help            Display this help message
  -l, --list            List available files in the file queue
  -a, --add             Insert a new file into the file queue table
  -d, --delete          Romove a existing file from the file queue table
Example commands:
  php filequeue.php --add "filename" "qc source" "yyyy-mm-dd(date)"
  php filequeue.php --delete "filename"
  php filequeue.php -l
```

* **To insert a new source data file**
```
nhlbi:/var/www/omics/admin> php filequeue.php --add "a_test.init.tsv" "UW.RNASeQC.v2.3.4" "2020-05-12"

New record created successfully for the 'a_test.init.tsv'!
```

* **To list all existing files in the file queue**
```
nhlbi:/var/www/omics/admin> php filequeue.php --list

filename        qc_source       qc_date
a_test.init.tsv UW.RNASeQC.v2.3.4       2020-05-12 00:00:00
```

* **To remove a file** 
```
nhlbi:/var/www/omics/admin> php filequeue.php --delete a_test.init.tsv

The file has been successfully removed!
```

* **More notes**: 
The `qc_source` field is a free text description of the source of the QC information in each file, current values include 'sample-study-dataset', 'Broad.RNASeQC.v2.3.4', 'UW.RNASeQC.v2.3.4'.


## Upload the source file for processing

Once the source file(s) info has been inserted into the master file list, upload the source file(s) to the directory `nhlbi:/var/www/admin/src/` for processing. Either use the command line tool `scp` below to copy files across the vms or `Filezilla`, a GUI client to upload files from local machine.

```
nhlbi:/var/www/omics/admin>scp <username>@<hostname>:<Path-To-Destination>/<filename> src/
```

## Process the source data 

Once the file info is in the master file list (`file_queue` table), and the source files have been uploaded, then run the command 

```
nhlbi:/var/www/omics/admin> php load_metrics.php
```

The script will automatically scan the `file_queue` table and the source file directory, and then output each pending file(s) name for confirmation before it starts processing. Or it will alert `No pending file has been found in the file_queue table!` if no pending data found.  

## Pre-calculate or update QC summary data

In order to speed up the performance when loading the `RNA-seq QC metrics` table, we pre-calculated figures and store them in the database (`qc_attributes_mapper` table). When each time we load new data into `qc_metrics` table, we will also need to update the pre-calculated numbers by running 

```
nhlbi:/var/www/omics/admin>php update_qc_summary.php
```

Note: We can also setup a cronjob for this command whenever needed.   

## Maintain the user whitelist

The Whole Genome and OMICS progress reports are sharing the same users whitelist. This whitelist used to be maintained by Kevin only but now the command is available for other admin users as well by running 

* **The tool usage/options**

```
nhlbi: /var/www/omics/admin> php user_whitelist.php --help

Usage:
  command [options] [arguments]
Options:
  -h, --help            Display this help message
  -a, --add             Insert a new user email into the whitelist
  -f, --find            Find whether an email exists in the whilelist
  -r, --remove          Remove an email from the whitelist
Example commands:
  php user_whitelist.php --add {email}
  php user_whitelist.php --find {email}
  php user_whitelist.php -r {email}
```

* **Command examples**
```
nhlbi:/var/www/omics/admin> php user_whitelist --add {user_email} 
```

```
nhlbi:/var/www/omics/admin> php user_whitelist --remove {user_email} 
```

```
nhlbi:/var/www/omics/admin> php user_whitelist --find {user_email} 
```