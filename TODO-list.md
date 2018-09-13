TODO:

02.13.18: make dnaorg_build.pl take a list of reference accessions (e.g. all norovirus RefSeqs) and have it also do the --onlybuild step of dnaorg_classify.pl, so you can get rid of that. 

04.10.18: a crappy realization, the way I decided to implement --xfeat gene doesn't work well for long CDS which are modelled as a series of mature peptides. Example is Norovirus NC_029646. First, the predictions will not necessarily match because there's one long model for the gene and the set of mat pept models for the CDS. Also, long genes will be modelled as HMMs (ugh). The worst part is that often the gene and CDS have the same boundaries so the proper way to do it is to just copy the CDS annotation to make the gene annotation, but that will be annoying to implement... For ebola the gene's don't match the CDS exactly.


