Here is the base schema of the database:

* **file_queue** table records each source data file we have received and processed. 
```
  `id` INT(4) NOT NULL AUTO_INCREMENT,
  `filename` VARCHAR(255) NOT NULL,
  `qc_source` VARCHAR(128),
  `qc_date` DATETIME NOT NULL, 
  `type` VARCHAR(64) NULL,
  `received_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `processed_at` TIMESTAMP NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `file_name_UNIQUE` (`filename` ASC))
```

* **samples** table stores samples' information 

```
  `id` VARCHAR(64) NOT NULL,
  `study_id` VARCHAR(128) NOT NULL,
  `dataset_id` VARCHAR(255) NOT NULL,
  `torid` VARCHAR(128) NULL DEFAULT NULL,  
  `investigator_id` VARCHAR(128) NULL DEFAULT NULL,  
  `family_id` VARCHAR(128) NULL DEFAULT NULL,  
  `good_faith_approved` VARCHAR(8) NULL DEFAULT NULL,  
  `tissue_type` VARCHAR(128) NULL DEFAULT NULL,  
  PRIMARY KEY (`id`)
```

* **qc_attributes_mapper** table contains all QC measures, which match the columns in the **qc_metrics** table. There are  currently 83 QC measures (including 4 empty ones). New QC measures will be inserted in this table **as a row** when become available. This table also holds the pre-calculated summary data. 

```   
  `id` INT(5) NOT NULL AUTO_INCREMENT,
  `field_name` VARCHAR(64) NOT NULL,
  `full_attribute` VARCHAR(255) NOT NULL,
  `weight` INT(1) NOT NULL DEFAULT 1,
  `mean` FLOAT NULL DEFAULT NULL,
  `sd` FLOAT NULL DEFAULT NULL,
  `min` FLOAT NULL DEFAULT NULL,
  `25pct` FLOAT NULL DEFAULT NULL,
  `50pct` FLOAT NULL DEFAULT NULL,
  `75pct` FLOAT NULL DEFAULT NULL,
  `max` FLOAT NULL DEFAULT NULL,
  `updated_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `extract_key_UNIQUE` (`field_name` ASC),
  UNIQUE INDEX `description_UNIQUE` (`full_attribute` ASC))
```

* **qc_metrics** tables: This table holds QC values for all 83 available QC measures of each sample. Again new qc measure will need to be added **as a new columns** when become available. 
Please Note: The column name must match the corresponding `field_name` in **qc_attributes_mapper** table.  

```
  `sample_id` VARCHAR(64) NOT NULL,
  `file_queue_id` INT(4) NULL DEFAULT NULL,
  `mapping_rate` FLOAT NULL DEFAULT NULL,
  `unique_rate_of_mapped` FLOAT NULL DEFAULT NULL,
  `dupli_rate_mapped` FLOAT NULL DEFAULT NULL,
  `dupli_rate_no_globins` FLOAT NULL DEFAULT NULL,
  `base_mismatch` FLOAT NULL DEFAULT NULL,
  `end_1_mapping_rate` FLOAT NULL DEFAULT NULL,
  `end_2_mapping_rate` FLOAT NULL DEFAULT NULL,
  `end_1_mismatch_rate` FLOAT NULL DEFAULT NULL,
  `end_2_mismatch_rate` FLOAT NULL DEFAULT NULL,
  `expression_profiling_efficiency` FLOAT NULL DEFAULT NULL,
  `high_quality_rate` FLOAT NULL DEFAULT NULL,
  `exonic_rate` FLOAT NULL DEFAULT NULL,
  `intronic_rate` FLOAT NULL DEFAULT NULL,
  `intergenic_rate` FLOAT NULL DEFAULT NULL,
  `intragenic_rate` FLOAT NULL DEFAULT NULL,
  `ambiguous_alignment_rate` FLOAT NULL DEFAULT NULL,
  `high_quality_exonic_rate` FLOAT NULL DEFAULT NULL,
  `high_quality_intronic_rate` FLOAT NULL DEFAULT NULL,
  `high_quality_intergenic_rate` FLOAT NULL DEFAULT NULL,
  `high_quality_intragenic_rate` FLOAT NULL DEFAULT NULL,
  `high_quality_ambiguous_alignment_rate` FLOAT NULL DEFAULT NULL,
  `discard_rate` FLOAT NULL DEFAULT NULL,
  `rrna_rate` FLOAT NULL DEFAULT NULL,
  `chimeric_alignment_rate` FLOAT NULL DEFAULT NULL,
  `end_1_sense_rate` FLOAT NULL DEFAULT NULL,
  `end_2_sense_rate` FLOAT NULL DEFAULT NULL,
  `avg_splits_per_read` FLOAT NULL DEFAULT NULL,
  `alter_alignments` FLOAT NULL DEFAULT NULL,
  `chimeric_reads` FLOAT NULL DEFAULT NULL,
  `duplicate_reads` FLOAT NULL DEFAULT NULL,
  `end_1_antisense` FLOAT NULL DEFAULT NULL,
  `end_2_antisense` FLOAT NULL DEFAULT NULL,
  `end_1_bases` FLOAT NULL DEFAULT NULL,
  `end_2_bases` FLOAT NULL DEFAULT NULL,
  `end_1_mapped_reads` FLOAT NULL DEFAULT NULL,
  `end_2_mapped_reads` FLOAT NULL DEFAULT NULL,
  `end_1_mismatches` FLOAT NULL DEFAULT NULL,
  `end_2_mismatches` FLOAT NULL DEFAULT NULL,
  `end_1_sense` FLOAT NULL DEFAULT NULL,
  `end_2_sense` FLOAT NULL DEFAULT NULL,
  `exonic_reads` FLOAT NULL DEFAULT NULL,
  `failed_vendor_qc` FLOAT NULL DEFAULT NULL,
  `high_quality_reads` FLOAT NULL DEFAULT NULL,
  `intergenic_reads` FLOAT NULL DEFAULT NULL,
  `intragenic_reads` FLOAT NULL DEFAULT NULL,
  `ambiguous_reads` FLOAT NULL DEFAULT NULL,
  `intronic_reads` FLOAT NULL DEFAULT NULL,
  `low_mapping_quality` FLOAT NULL DEFAULT NULL,
  `low_quality_reads` FLOAT NULL DEFAULT NULL,
  `mapped_duplicate_reads` FLOAT NULL DEFAULT NULL,
  `mapped_reads` FLOAT NULL DEFAULT NULL,
  `mapped_unique_reads` FLOAT NULL DEFAULT NULL,
  `mismatched_bases` FLOAT NULL DEFAULT NULL,
  `non_globin_reads` FLOAT NULL DEFAULT NULL,
  `non_globin_duplicate_reads` FLOAT NULL DEFAULT NULL,
  `reads_excluded_from_exon_counts` FLOAT NULL DEFAULT NULL,
  `reads_used_for_intron_exon_counts` FLOAT NULL DEFAULT NULL,
  `rrna_reads` FLOAT NULL DEFAULT NULL,
  `total_bases` FLOAT NULL DEFAULT NULL,
  `total_mapped_pairs` FLOAT NULL DEFAULT NULL,
  `total_reads` FLOAT NULL DEFAULT NULL,
  `unique_mapping_vendor_qc_passed_reads` FLOAT NULL DEFAULT NULL,
  `unpaired_reads` FLOAT NULL DEFAULT NULL,
  `read_length` FLOAT NULL DEFAULT NULL,
  `genes_detected` FLOAT NULL DEFAULT NULL,
  `estimated_library_complexity` FLOAT NULL DEFAULT NULL,
  `genes_used_in_3_bias` FLOAT NULL DEFAULT NULL,
  `mean_3_bias` FLOAT NULL DEFAULT NULL,
  `median_3_bias` FLOAT NULL DEFAULT NULL,
  `3_bias_std` FLOAT NULL DEFAULT NULL,
  `3_bias_mad_std` FLOAT NULL DEFAULT NULL,
  `3_bias_25th_percentile` FLOAT NULL DEFAULT NULL,
  `3_bias_75th_percentile` FLOAT NULL DEFAULT NULL,
  `average_fragment_length` FLOAT NULL DEFAULT NULL,
  `fragment_length_median` FLOAT NULL DEFAULT NULL,
  `fragment_length_std` FLOAT NULL DEFAULT NULL,
  `fragment_length_mad_std` FLOAT NULL DEFAULT NULL,
  `median_of_avg_transcript_coverage` FLOAT NULL DEFAULT NULL,
  `median_of_transcript_coverage_std` FLOAT NULL DEFAULT NULL,
  `median_of_transcript_coverage_cv` FLOAT NULL DEFAULT NULL,
  `median_exon_cv` FLOAT NULL DEFAULT NULL,
  `exon_cv_mad` FLOAT NULL DEFAULT NULL,  
  PRIMARY KEY (`sample_id`))
```

* **datasets** table holds information of each dataset. (However we currently do not have any data yet in this table). 

```
  `id` VARCHAR(255) NOT NULL,
  `desc` VARCHAR(255) NULL,
  `center_id` INT(3) NOT NULL,
  `arrive_date` DATETIME NOT NULL,
  `init_location` VARCHAR(255) NULL,
  `backup_location` VARCHAR(255) NULL,
  `globus_location` VARCHAR(255) NULL,
  `release_status` VARCHAR(45) NULL,
  `exchange_area_status` VARCHAR(45) NULL,
  `study_release_date` DATETIME NULL,
  `study_release_method` VARCHAR(45) NULL,
  `dbgap_okey` INT(1) NULL,
  `dbgap_submit_date` DATETIME NULL,
  PRIMARY KEY (`id`)
```

* **studies** table holds information of each study. (However we currently do not have any data yet in this table). 

```
  `id` VARCHAR(128) NOT NULL,
  `center_id` INT(3) NOT NULL,
  `pi` VARCHAR(64) NULL,
  `phs_number` VARCHAR(64) NULL,
  `downloader` VARCHAR(255) NULL,
  `alt_downloader` VARCHAR(255) NULL,
  PRIMARY KEY (`id`)
```

* **centers** table holds information of each center. (However we currently do not have any data yet in this table). 

```
  `id` int(3) NOT NULL AUTO_INCREMENT,
  `name` varchar(16) NOT NULL,
  `desc` varchar(96) DEFAULT NULL,
  `designdesc` text,
  `datatype` varchar(64) DEFAULT NULL,
  PRIMARY KEY (`id`)
```