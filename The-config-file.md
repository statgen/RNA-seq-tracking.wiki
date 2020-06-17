The OMICS progress report shares the config file with whole genome, which is located in "/var/www/config.php". 

Three sections are being defined in the config file:

* MySQL database server
```
//TOPMed RNA-seq data source
define('RNASEQ_DB_SERVER_NAME', 'topmed-db.csgstat.sph.umich.edu');
define('RNASEQ_DB_USER_NAME',   'xxxxxxx');
define('RNASEQ_DB_PASSWORD',    'xxxxxxx');
define('RNASEQ_DB_NAME',        'rna_seq');
```


* Google login (Do not modify Google cient ID and secret)

```
define('REDIRECT_URI_OMICS', 'http://nhlbi.sph.umich.edu/omics');
```


* User whitelist in an array to run admin tools

```
define("OMICS_ADMIN_USERS", serialize(
  array (
    'kevinwli',
    'tblackw',
    'albertvs'
  )
 )
);
```