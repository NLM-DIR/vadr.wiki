- Get rid of CDS' composed of mature peptides and make a single model for the full CDS and then annotate MPs by parsing the alignment output of the CDS. This would still work for overlapping MPs. May have to wait for HMMER4, if it will even be possible with that. I think the original motivation for breaking down CDS into MPs was because many polyprotein CDS are very long, but now I regret it. Much of the complexity of the code is for dealing with CDS-mp that I think would go away if I just annotated them with one model.

- instead of using nhmmscan to classify seqs, use cmsearch --trmF3 which should be faster. See Ebola seq for an example which takes about 100s for a single full length seq. One issue is that I'll have to cmbuild the Ebola models (thought I won't have to calibrate them).

