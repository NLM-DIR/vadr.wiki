TODO:

02.13.18: make dnaorg_build.pl take a list of reference accessions (e.g. all norovirus RefSeqs) and have it also do the --onlybuild step of dnaorg_classify.pl, so you can get rid of that. 

04.10.18: a crappy realization, the way I decided to implement --xfeat gene doesn't work well for long CDS which are modelled as a series of mature peptides. Example is Norovirus NC_029646. First, the predictions will not necessarily match because there's one long model for the gene and the set of mat pept models for the CDS. Also, long genes will be modelled as HMMs (ugh). The worst part is that often the gene and CDS have the same boundaries so the proper way to do it is to just copy the CDS annotation to make the gene annotation, but that will be annoying to implement... For ebola the gene's don't match the CDS exactly.

11.02.18: 
* figure out a way to detect if a feature that should be there is missing, e.g. a CDS in the middle of a genome is deleted; 
* determine if a sequence should fail due to low coverage - nonhomologous sequence at ends?

11.05.18:
* way to eventually deal with multiple segment CDS protein validation, e.g ebola and maize streak: search both the full sequence and the predicted CDS (CM predictions of multiple segments concatenated together) with blastx, save only the top hit by score for each CDS; if the top hit is to the predicted CDS we will have to take care to get the coordinates right...right? or do we only need to determine distance of blastx alignment from end of 5' and 3' end, and then modify the predicted 5' and 3' end appropriately?? Alejandro's proposed method of taking min 5' end of top two hits for ebola 2 segment CDS and max 3' end of top two hits will miss if there is missing sequence in the middle of the two hits.

11.06.18:
* add codon_start prediction for b5e and/or b3e predictions based on model start position of alignment, duh. Then allow nm3 errors for these guys. A sequence that goes from M..N in the model with or without b5e and/or b3e, should have sequence length L such that L%3 == (N-M+1)%3. But, do we really want to have nm3 errors for b5e+b3e (or even b5e or b3e)? If we have a b5e+b3e then the full partial seq is in a single gene, so the annotation endpoints are almost certainly correct, and it doesn't matter if the alignment to the model is not exactly correct. Need to think about this some more.

12.17.18:
For dup errors, store start/stop/score of second hit, so it can be output in feature table error

12.20.18:
Replace cmscan of individual models with cmalign to a single model of the full RefSeq. One complication is that divergent or nonhomologous sequences will likely cause cmalign to fail due to too big a required matrix. This shouldn't happen when dnaorg_classify.pl is called first with LowCoverage causing a classification failure that results in the sequence not being aligned (not sure if LowCoverage currently does that, but I think that it does). But it could happen when dnaorg_annotate.pl is run outside of dnaorg_classify.pl. Real solution is to have a single executable that does both, and allows exit after classification, because there's really no reason to do annotate with classification if it is going to screen for seqs that would cause annotation to fail. However, I don't want to do that prior to the paper because it is too much work -- save that for v2. A workaround is to align seqs in blocks of N (10? 100?) catch that cmalign failure, and rerun all seqs in that block again in blocks of 1, then the second time you see that failure you know what sequence is causing it and you can report that that sequence failed annotation due to 'no hits' or something similar.
If I do try this, I'll want to compare against hmmalign. I think maybe the ends of the alignment will still be an issue, but maybe not.

01.13.19:
Bug if error message includes two or more !out_product,out_gene! strings or the like (example: AB933749.1, Norovirus). I think the fix is to just change the 'if' at line 2168 of dnaorg.pm ('if($ret_msg =~ /\!([^\!]*)\!/)') in develop branch commit 05866a0) to a 'while()' but did not have time to test yet.