- check why longest insert/delete isn't reported upon insertnp deletinp alerts, example: MK543932 on FP-62 jira ticket
- change "valid stop codon in CM prediction" to "" or something else for features with unexplen alerts (see fp-11)
- add per-type to --alt_list output (sequence or feature)
- consider sync'ing up alert short descriptions and GPIPE errors (e.g. CDS_HAS_STOP_CODON ne UNEXPECTED_STOP_CODON - can this be reported for mat_peptides anymore?) see VIV-1234 7/25 comment 3:17pm
- column explanations for .tbl files in README.txt or other documentation
- consider renaming output files, .tbl is feature table in both VIGOR and VAPiD...
- consider adding --p7ml option to cmbuild call in v-build?
- Infernal 1.1.3 release
  * cmbuild --ereforce, to enable upweighting of sequences (so 1 seq alignment could get ere of 1.0)