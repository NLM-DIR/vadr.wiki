- do not save .tfile files unless an option is used to do so
- consider making 8Gb cmalign matrix limit and qsub 16Gb limit option-changeable
- summary list of annotations in log file should include a row for 'none' - sequences that have c_noa errors git(don't match anything)
- summary list of annotations in log file maybe shouldn't have 'notannot' column (this number is covered by #fail column)
- validate that CM names <name> in the .minfo file are valid -- a CM named <name> should exist in the CM file (not sure best way to do this cmfetch ? grep NAME?, cmstat call?)
- deal with fact that you can't build a blast db out of some sequences with certain names, e.g. gi|514395|dbj|D17763.1|HPCEGS/340..9405:+
- column explanations for .tbl files

complete:
- [822ffee] fix bug identified by Susan 06/27/19, if no seqs get classified to any model, VADR hangs at classification stage
- [already ok] make sure if no sequences pass classification that it still works (is it possible for >= 1 seq to get to classification stage but 0 seqs to get to alignment stage?)
- [3509809] update header of qsubinfo file
