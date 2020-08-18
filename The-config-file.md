The OMICS progress report shares the same config file with the Whole genome report, which is located in "/var/www/config.php". 

Three sections are being defined in the config file for the OMICS data:

* MySQL database server
```
//TOPMed RNA-seq data source
define('RNASEQ_DB_SERVER_NAME', 'topmed-db.csgstat.sph.umich.edu');
define('RNASEQ_DB_USER_NAME',   'xxxxxxx');
define('RNASEQ_DB_PASSWORD',    'xxxxxxx');
define('RNASEQ_DB_NAME',        'rna_seq');
```


* Google login (Do not modify Google client ID and secret)

```
define('REDIRECT_URI_OMICS', 'http://nhlbi.sph.umich.edu/omics');
```


* The admin users who are allowed to run the admin CLI tools

```
define("OMICS_ADMIN_USERS", serialize(
  array (
    'username1',
    'username2',
    'username3'
  )
 )
);
```