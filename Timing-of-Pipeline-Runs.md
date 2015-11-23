###Approximate duration of pipeline tasks demonstrated by example datasets

###### Affymetrix QC: 

| Pipeline                | Dataset   | Samples |
| :-------------          |:------------- |:------------- |
| **Affymetrix QC**       | affyqc | 76 .CEL files | 



| Task   | Timestamp |                
|:-------------| :-------------  |
do_affygenoqc: |2015-09-01 19:48:14 |
sort_affygenoqc_byQCR: | 2015-09-01 19:49:56 |
sort_affygenoqc_byCQC: | 2015-09-01 19:50:07 |
find_failed_affygenoqc: | 2015-09-01 19:50:18 |
filter_passed_affygenoqc: | 2015-09-01 19:50:29 |
find_mean_cqc: | 2015-09-01 19:50:40 |
extract_namesof_genoqcfiltered: | 2015-09-01 20:14:56 |
extract_paths2genoqcfiltered: | 2015-09-01 20:15:07 |
do_affygenoprobeset: | 2015-09-01 20:15:18 |
sort_birdseedreport_byCR: | 2015-09-01 20:39:24 |
find_failed_birdseedreport: | 2015-09-01 20:39:35 |
filter_passed_affygenoprobeset: | 2015-09-01 20:39:46 |
extract_namesof_genoprobesetfiltered: | 2015-09-01 20:39:57 |
extract_paths2birdseedreportfiltered: | 2015-09-01 20:40:08 |
do_affygenoprobeset_2nd_pass: | 2015-09-01 20:40:39 |
birdseed2plink: | 2015-09-01 21:03:24 |
copy_mapfile: | 2015-09-01 21:15:17 |
copy_pedfile: | 2015-09-01 21:15:28 |
rename_celfiles_map_as_celfiles_preaddrsidmap: | 2015-09-01 21:17:10 |
add_dummy_rsids: | 2015-09-01 21:19:11 |
make_celfiles_binary: | 2015-09-01 21:19:32 |
make_pheno_cases_file: |2015-09-01 21:19:43 | 
update_plink_phenotypes: |2015-09-01 21:19:54 | 



######Pipeline run times can also be viewed in the log by typing the following at the bash prompt:

```bash
cd witsGWAS
less -S example_datasets/affyqc/E-MTAB-3729-qcaffy-Magosi-2015-09-01_19-48-13/log_qcaffymetrix/pipeline_qcaffymetrix.log 
```

---

###### PLINK QC:

| Pipeline                | Dataset   | Samples | Gender info |
| :---------------------- |:------------- |:------------- |:------------- |
| **PLINK QC**            | plinkqc | 1023 cases, 977 controls | 997 males, 1003 females | 



###### PLINK QC: tasks1-5of20

| Task   | Timestamp |                
|:-------------| :-------------  |
checkfor_duplicate_markers: | 2015-09-02 04:49:58 |
write_out_duplicate_markers: | 2015-09-02 04:50:29 |
extract_duplicate_marker_rsids: | 2015-09-02 04:50:41 |
remove_duplicate_markers: | 2015-09-02 04:50:52 |
identify_indiv_discordant_sexinfo: | 2015-09-02 04:51:43 |
find_fail_sexcheck: | 2015-09-02 04:51:54 |
calc_sample_missingness: | 2015-09-02 04:52:05 |
calc_sample_heterozygosity: | 2015-09-02 04:52:16 |
generate_miss_het_plot: | 2015-09-02 04:52:27 |

-

###### PLINK QC: tasks6-14of20

| Task   | Timestamp |                
|:-------------| :-------------  |
find_indiv_with_high_miss_extreme_het: | 2015-09-02 04:58:37 |
prune_for_IBD: | 2015-09-02 04:58:48 |
calculate_IBD: | 2015-09-02 04:58:59 |
calculate_IBD_min_piHat: | 2015-09-02 04:59:21 |
sort_by_piHat: | 2015-09-02 04:59:42 |
filter_related_indiv: | 2015-09-02 04:59:53 |
join_qcplink_failed_indiv_into_singlefile: | 2015-09-02 05:00:14 |
remove_qcplink_failed_indiv: | 2015-09-02 05:00:27 |
calc_maf: | 2015-09-02 05:00:38 |
generate_maf_plot: | 2015-09-02 05:00:49 |
calc_SNP_missingness: | 2015-09-02 05:01:02 |
generate_SNP_miss_plot: | 2015-09-02 05:01:13 |
calc_SNP_differential_missingness: | 2015-09-02 05:01:34 |
generate_diff_miss_plot: | 2015-09-02 05:01:46 |

-

###### PLINK QC: tasks15-20of20

| Task   | Timestamp |                
|:-------------| :-------------  |
find_SNPs_extreme_diff_miss: | 2015-09-02 05:06:36 |
find_SNPs_extreme_HWE_deviations: | 2015-09-02 05:06:47 |
find_unaffected_for_HWE_plot: | 2015-09-02 05:06:58 |
generate_hwe_plot: | 2015-09-02 05:07:09 |
remove_SNPs_failing_Qc: | 2015-09-02 05:07:30 |
find_xchr_SNPs: | 2015-09-02 05:07:42 |
remove_xchr_SNPs: | 2015-09-02 05:07:53|
prune_qced_plink_for_pca: | 2015-09-02 05:08:04 | 
extract_prunein_qcedplink_for_pca: | 2015-09-02 05:08:15 |
do_pca_on_pruned_qcedplink: | 2015-09-02 05:08:26 |
do_twstats_on_pca_results: | 2015-09-02 05:49:14 |

-

######Pipeline run times can also be viewed in the log by typing the following at the bash prompt:

```bash
cd witsGWAS
less -S example_datasets/plinkqc/RAW_GWA_DATA-qcplink-Magosi-2015-09-02_04-49-57/log_qcplink_tasks1-5of20/pipeline_qcplink_tasks1-5of20.log

cd witsGWAS
less -S example_datasets/plinkqc/RAW_GWA_DATA-qcplink-Magosi-2015-09-02_04-49-57/log_qcplink_tasks6-14of20/pipeline_qcplink_tasks6-14of20.log

cd witsGWAS
less -S example_datasets/plinkqc/RAW_GWA_DATA-qcplink-Magosi-2015-09-02_04-49-57/log_qcplink/pipeline_qcplink_tasks6-14of20.log
```

---

###### Basic Association Testing:

| Pipeline                | Dataset   | Samples | Gender info |
| :---------------------- |:------------- |:------------- |:------------- |
| **Association testing** | assoc_testing | 2000 cases, 2000 controls | 2000 males, 2000 females | 
 

| Task   | Timestamp |                
|:-------------| :-------------  |
prune_for_assoc_testing: | 2015-09-01 21:02:21 |
extract_prunein_SNPs: | 2015-09-01 21:03:33 |
do_basic_assoc_test: | 2015-09-01 21:15:16 |
plot_manhattan_qq: | 2015-09-01 21:15:27 |
generate_clusters_for_cmh: | 2015-09-01 21:17:09 |
do_cmh_adjusted_assoc: | 2015-09-01 21:19:10 |


######Pipeline run times can also be viewed in the log by typing the following at the bash prompt:

```bash
cd witsGWAS
less -S example_datasets/assoc_testing/RAW_GWA_DATA2-assoc-2015-09-01_21-02-20/log_assoc_testing/pipeline_assoc_testing.log
```
