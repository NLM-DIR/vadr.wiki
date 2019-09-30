- BIASED alert code error message has < 0.25 instead of > 0.25
- CONSIDER making BIASED a non-fatal error
- check why longest insert/delete isn't reported upon insertnp deletinp alerts, example: MK543932 on FP-62 jira ticket
- change "valid stop codon in CM prediction" to "" or something else for features with unexplen alerts (see fp-11)
- add per-type to --alt_list output (sequence or feature)
- consider sync'ing up alert short descriptions and GPIPE errors (e.g. CDS_HAS_STOP_CODON ne UNEXPECTED_STOP_CODON - can this be reported for mat_peptides anymore?) see VIV-1234 7/25 comment 3:17pm
- column explanations for .tbl files in README.txt or other documentation
- consider renaming output files, .tbl is feature table in both VIGOR and VAPiD...
- consider adding --p7ml option to cmbuild call in v-build?
- Infernal 1.1.3 release
  * cmbuild --ereforce, to enable upweighting of sequences (so 1 seq alignment could get ere of 1.0)


complete:
- [0d64451] deal with fact that you can't build a blast db out of some sequences with certain names, e.g. gi|514395|dbj|D17763.1|HPCEGS/340..9405:+
- [2663174] validate that CM names <name> in the .minfo file are valid -- a CM named <name> should exist in the CM file (not sure best way to do this cmfetch ? grep NAME?, cmstat call?)
- [f4686c6] summary list of annotations in log file should include a row for 'none' - sequences that have c_noa errors git(don't match anything)
- [f4686c6] summary list of annotations in log file maybe shouldn't have 'notannot' column (this number is covered by #fail column)
- [fb81d17] consider making 8Gb cmalign matrix limit and qsub 16Gb limit option-changeable
- [4e766a8] do not save .tfile files unless an option is used to do so
- [822ffee] fix bug identified by Susan 06/27/19, if no seqs get classified to any model, VADR hangs at classification stage
- [already ok] make sure if no sequences pass classification that it still works (is it possible for >= 1 seq to get to classification stage but 0 seqs to get to alignment stage?)
- [3509809] update header of qsubinfo file
