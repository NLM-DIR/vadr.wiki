- check why longest insert/delete isn't reported upon insertnp deletinp alerts, example: MK543932 on FP-62 jira ticket
- change "valid stop codon in CM prediction" to "" or something else for features with unexplen alerts (see fp-11)
- column explanations for .tbl files in README.txt or other documentation
- consider adding --p7ml option to cmbuild call in v-build?
- Infernal 1.1.3 release
  * cmbuild --ereforce, to enable upweighting of sequences (so 1 seq alignment could get ere of 1.0)