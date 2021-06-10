## [How to annotate SARS-CoV-2 sequences with VADR v1.2 or later version](#howto)

## [SARS-CoV-2 VADR models](#sarscov2models)

## [Example annotation of SARS-CoV-2 sequences](#example)

## [Identifying and annotating *Coronaviridae* sequences other than SARS-CoV-2 using a larger VADR model library](#extended)

## [Building new *Coronaviridae* models](#build)

## [Additional VADR documentation](#docs)

---

## <a name="howto"></a>How to annotate SARS-CoV-2 sequences with VADR
   v1.2 or later version:

1. Download and install the latest version of VADR, following the
   instructions on this [page](https://github.com/ncbi/vadr/blob/master/documentation/install.md)

2. Download the latest SARS-CoV-2 vadr models (version 1.2-2, gzipped
   tarball) from
   [here](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/sarscov2/1.2-2/vadr-models-sarscov2-1.2-2.tar.gz),
   unpack them (e.g. `tar xfz <tarball.gz>`). Note the path to the
   directory name created (`<sarscov2-models-dir-path>`) for step 3.

3. <a name="trim">Remove terminal ambiguous nucleotides from your
   input fasta sequence file using the `fasta-trim-terminal-ambigs.pl`
   script in `$VADRSCRIPTSDIR/miniscripts/`.  The GenBank SARS-CoV-2
   submission processing pipeline removes ambiguous nucleotides from
   the beginning and ends of sequences and also sequences that are
   less than 50nt or more than 30,000nt (after trimming) prior to
   running VADR, so to make sure your local VADR results are
   consistent with GenBank's VADR results, you should trim terminal
   ambiguous nucleotides first.
   
   ***WARNING: the `fasta-trim-terminal-ambigs.pl` script will not
   exactly reproduce the trimming that the GenBank pipeline does in
   some rare cases, but should fix the large majority of the
   discrepancies you might see between local VADR results and GenBank
   results.***

   To remove terminal ambiguous nucleotides from your sequence file
   `<input-fasta-file>` and to remove short and long sequences to create a new trimmed file
   `<trimmed-fasta-file>`, execute:

```
$VADRSCRIPTSDIR/miniscripts/fasta-trim-terminal-ambigs.pl --minlen 50 --maxlen 30000 <input-fasta-file> > <trimmed-fasta-file>
```        

4. Run the `v-annotate.pl` program on an input trimmed fasta file with
   SARS-CoV-2 sequences using the recommended command and options
   below (the command is long so you will likely have to scroll to the right to view the entire command).

   ***NOTE: SARS-CoV-2 annotation using VADR v1.2 now requires 2Gb of
   RAM per thread, down from 64Gb RAM with v1.1.3. This command runs
   multithreaded on up to 8 CPUs, and so is only recommended if you have at
   least 8 CPUs and 16Gb RAM available. To run on `<n>` CPUs instead,
   replace `--cpu 8` with `--cpu <n>`. To run single threaded on a
   single CPU remove the `--cpu 8` option. The `--split` and `--cpu` options
   are incompatible with `-p`.***

```
v-annotate.pl --split --cpu 8 --glsearch -s -r --nomisc --mkey sarscov2 --lowsim5term 2 --lowsim3term 2 --alt_fail lowscore,fstukcnf,insertnn,deletinn --mdir <sarscov2-models-dir-path> <fasta-file-to-annotate> <output-directory-to-create>
```

---
## <a name="sarscov2models"></a>SARS-CoV-2 VADR models

As of April 13, 2021, the VADR model library used by GenBank for
SARS-CoV-2 annotation ([`vadr-models-sarscov2-1.2-2` model
library](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/sarscov2/1.2-2))
includes four SARS-CoV-2 models: `NC_045512`, `NC_045512-del28254`,
`NC045512-MW422255` (B.1.1.7), and `NC_045512-MW809059` (B.1.525). You
can determine which model was used to annotate any given input
sequence in the `.sqa` vadr output files described more
[here](https://github.com/ncbi/vadr/blob/master/documentation/formats.md).

1. `NC_045512` model: based on the
RefSeq [NC_045512.2](https://www.ncbi.nlm.nih.gov/nuccore/NC_045512.2)
sequence, has a length of 29903 nt.
 
2. `NC_045512-del28254` model:  identical to the `NC_045512` model
except that the single nucleotide at position 28254 is deleted. This
single nucleotide deletion affects the stop codon for the ORF8 CDS
relative to the `NC_045512` RefSeq, extending the length of ORF8 by
four amino acids in the `NC_045512-del28254` model relative to the
`NC_045512` RefSeq model. Length is 29902 nt.

3. `NC_045512-MW422255` model: aimed at facilitating submission of
sequences from the B.1.1.7 lineage. The length of this model is 29884
nt. It is based on the
[MW422255.1](https://www.ncbi.nlm.nih.gov/nuccore/MW422255.1) sequence
***but*** modified as follows: 
   * extending the MW422255 sequence by 54 nt on the 5' end and 67 nt 
     on the 3' end so the 5' and 3' ends match up with the NC_045512
     RefSeq sequence, using the nucleotides from NC_045512
   * replacing the 8 N nucleotides with the corresponding nucleotide
   from NC_045512


4. `NC_045512-MW809059` model: aimed at facilitating submission of sequences from the lineage currently referred to as B.1.525. The length of this model is 29830 nt. It is based on the [MW809059.1](https://www.ncbi.nlm.nih.gov/nuccore/MW809059.1) sequence ***but*** modified as follows:  
   * extending the MW809059 sequence by 2 nt on the 5' end and 50 nt on
     the 3' end so the 5' and 3' ends match up with the NC_045512 RefSeq
     sequence, using the nucleotides from NC_045512

The following table includes information on the 12 CDS features
in the NC_045512 RefSeq and the two variant models:


| CDS product                    | gene    | `NC_045512` model positions | `NC_045512-MW422255` model positions | `NC_045512-MW809059` model positions |
|--------------------------------|---------|-----------------------------|--------------------------------------|--------------------------------------|
| ORF1ab polyprotein             | ORF1ab  | 266-13468,13468-21555 | 266-13459,13459-21546 | 266-13459,13459-21546 |
| ORF1a polyprotein              | ORF1ab  | 266-13483             | 266-13474             | 266-13474             |
| surface glycoprotein           | S       | 21563-25384           | 21554-25366           | 21554-25366           |
| ORF3a protein                  | ORF3a   | 25393-26220           | 25375-26202           | 25375-26202           |
| envelope protein               | E       | 26245-26472           | 26227-26454           | 26227-26454           | 
| membrane glycoprotein          | M       | 26523-27191           | 26505-27173           | 26505-27173           |
| ORF6 protein                   | ORF6    | 27202-27387           | 27184-27369           | 27184-27366           |
| ORF7a protein                  | ORF7a   | 27394-27759           | 27376-27741           | 27373-27738           |
| ORF7b                          | ORF7b   | 27756-27887           | 27738-27869           | 27735-27866           |
| *ORF8 protein*                 | *ORF8*  | *27894-28259*         | *27876-27956*         | *27873-28238*         |
| nucleocapsid phosphoprotein    | N       | 28274-29533           | 28255-29514           | 28253-29509           |
| ORF10 protein                  | ORF10   | 29558-29674           | 29539-29655           | 29534-29650           |

The ORF8 protein CDS is italicized above because it
is 285nt (95aa) shorter in the NC_045512-MW422255 model due to an
earlier stop codon and it is annotated as `truncated ORF8 protein` in
the output VADR feature table file in sequences classified to the
NC_045512-MW422255 model.

## <a name="example">Example annotation of SARS-CoV-2 sequences

This section shows output from an example `v-annotate.pl` annotation of three
SARS-CoV-2 sequences from GenBank using the same command and options that 
GenBank currently uses to screen incoming SARS-CoV-2 sequences. 

The fasta file of those three sequences can be downloaded
[here](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/sarscov2/pretrim.sars-cov2.3.fa).

(A similar example for norovirus sequences, which may contain more details on certain aspects, is [here](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#v-annotatepl-example-usage-).)

For this example, the SARS-CoV-2 model directory is in `/usr/local/vadr-models-sarscov2-1.2-2`
and the `pretrim.sars-cov2.3.fa` sequence file is in the current directory. We will create a new file
`sars-cov2.3.fa` with trimmed sequences in the next step. 

As explained [above](#trim), remove terminal ambiguous nucleotides and sequences that are shorter than 50nt or
longer than 30,000nt with the command:

```
$VADRSCRIPTSDIR/miniscripts/fasta-trim-terminal-ambigs.pl --minlen 50 --maxlen 30000 pretrim.sars-cov2.3.fa > sars-cov2.3.fa
```

Next, to annotate the trimmed sequences using the recommended
`v-annotate.pl` options for SARS-CoV-2, run the following command (scroll to the
right to see full command), which will create a new directory called
`my3` into which VADR output files will be written.

```
v-annotate.pl --split --cpu 8 --glsearch -s -r --nomisc --mkey sarscov2 --lowsim5term 2 --lowsim3term 2 --alt_fail lowscore,fstukcnf,insertnn,deletinn --mdir /usr/local/vadr-models-sarscov2-1.2-2 sars-cov2.3.fa my3
```

The options used are explained [further below](#exampleoptions).

When you execute the above command, you should see output similar to the following block that lists relevant environment variable values, and input arguments and options:
```
# v-annotate.pl :: classify and annotate sequences using a CM library
# VADR 1.2 (April 2021)
# - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# date:              Mon Apr 12 07:19:14 2021
# $VADRBIOEASELDIR:  /usr/local/vadr-install-1.2/Bio-Easel
# $VADRBLASTDIR:     /usr/local/vadr-install-1.2/ncbi-blast/bin
# $VADREASELDIR:     /usr/local/vadr-install-1.2/infernal/binaries
# $VADRINFERNALDIR:  /usr/local/vadr-install-1.2/infernal/binaries
# $VADRMODELDIR:     /usr/local/vadr-install-1.2/vadr-models-calici
# $VADRSCRIPTSDIR:   /usr/local/vadr-install-1.2/vadr
#
# sequence file:                                                                       sars-cov2.3.fa
# output directory:                                                                    my3
# specify that alert codes in <s> cause FAILure:                                       lowscore,fsthicnf,fstlocnf,insertnn,deletinn [--alt_fail]
# .cm, .minfo, blastn .fa files in $VADRMODELDIR start with key <s>, not 'vadr':       sarscov2 [--mkey]
# model files are in directory <s>, not in $VADRMODELDIR:                              /usr/local/vadr-models-sarscov2-1.2-2 [--mdir]
# in feature table for failed seqs, never change feature type to misc_feature:         yes [--nomisc]
# lowsim5{s,f}/LOW_{FEATURE_}SIMILARITY_START minimum length is <n>:                   2 [--lowsim5term]
# lowsim3{s,f}/LOW_{FEATURE_}SIMILARITY_END minimum length is <n>:                     2 [--lowsim3term]
# use max length ungapped region from blastn to seed the alignment:                    yes [-s]
# replace stretches of Ns with expected nts, where possible:                           yes [-r]
# split input file into chunks, run each chunk separately:                             yes [--split]
# parallelize across <n> CPU workers (requires --split or --glsearch):                 8 [--cpu]
# - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

Next, `v-annotate.pl` will output information as it proceeds through different steps of the analysis:
```
# Validating input                                                                        ... done. [    0.3 seconds]
# Splitting sequence file into chunks to run independently in parallel on 8 processors    ... done. [    0.0 seconds]
# Executing 1 script to process 1 partition(s) of all 3 sequence(s)                       ... done. [   13.1 seconds]
# Merging and finalizing output                                                           ... done. [    1.1 seconds]
```

With the `--split --cpu 8` options, the input fasta script is split up
into chunks of about 10 full length SARS-CoV-2 each and runs
`v-annotate.pl` separately on those chunks on 8 different CPUs in
parallel. When all sequences are finished processing the main script
merges the output together. In this example, there are only 3
sequences so there is only 1 chunk run on 1 CPU, but with larger input
sequence files, there will be more chunks run in parallel.

The `v-annotate.pl` output then includes a summary of the classification of sequences, and the alerts reported:
```
# Summary of classified sequences:
#
#                                           num   num   num
#idx  model      group         subgroup    seqs  pass  fail
#---  ---------  ------------  ----------  ----  ----  ----
1     NC_045512  Sarbecovirus  SARS-CoV-2     3     2     1
#---  ---------  ------------  ----------  ----  ----  ----
-     *all*      -             -              3     2     1
-     *none*     -             -              0     0     0
#---  ---------  ------------  ----------  ----  ----  ----
#
# Summary of reported alerts:
#
#     alert     causes   short                            per    num   num  long
#idx  code      failure  description                     type  cases  seqs  description
#---  --------  -------  ---------------------------  -------  -----  ----  -----------
1     cdsstopn  yes*     CDS_HAS_STOP_CODON           feature      2     1  in-frame stop codon exists 5' of stop position predicted by homology to reference
2     cdsstopp  yes*     CDS_HAS_STOP_CODON           feature      2     1  stop codon in protein-based alignment
3     peptrans  yes*     PEPTIDE_TRANSLATION_PROBLEM  feature     26     1  mat_peptide may not be translated because its parent CDS has a problem
#---  --------  -------  ---------------------------  -------  -----  ----  -----------
```
And finally a list of the output files created:
```
# Output printed to screen saved in:                              my3.vadr.log
# List of executed commands saved in:                             my3.vadr.cmd
# List and description of all output files saved in:              my3.vadr.filelist
# esl-seqstat -a output for input fasta file saved in:            my3.vadr.seqstat
# 5 column feature table output for passing sequences saved in:   my3.vadr.pass.tbl
# 5 column feature table output for failing sequences saved in:   my3.vadr.fail.tbl
# list of passing sequences saved in:                             my3.vadr.pass.list
# list of failing sequences saved in:                             my3.vadr.fail.list
# list of alerts in the feature tables saved in:                  my3.vadr.alt.list
# fasta file with passing sequences saved in:                     my3.vadr.pass.fa
# fasta file with failing sequences saved in:                     my3.vadr.fail.fa
# per-sequence tabular annotation summary file saved in:          my3.vadr.sqa
# per-sequence tabular classification summary file saved in:      my3.vadr.sqc
# per-feature tabular summary file saved in:                      my3.vadr.ftr
# per-model-segment tabular summary file saved in:                my3.vadr.sgm
# per-model tabular summary file saved in:                        my3.vadr.mdl
# per-alert tabular summary file saved in:                        my3.vadr.alt
# alert count tabular summary file saved in:                      my3.vadr.alc
# alignment doctoring tabular summary file saved in:              my3.vadr.dcr
# ungapped seed alignment summary file (-s) saved in:             my3.vadr.sda
# replaced stretches of Ns summary file (-r) saved in:            my3.vadr.rpn
#
# All output files created in directory ./my3/
#
# Elapsed time:  00:00:14.73
#                hh:mm:ss
# 
[ok]
```

Note that all the output files will be in the newly created `my3` directory.
The `Summary of classified sequences` listed that two sequences passed and one failed.
The file `my3.vadr.pass.list`, lists the two sequences that passed:
```
MT159720.1
MT308693.1
```
and `my3.vadr.fail.list` lists the one sequence that failed:
```
MT159720.1/1406-G-to-T
```

Also, FASTA-formatted sequence files for each the passing and failing
sequences are `my3.vadr.pass.fa` and `my3.vadr.fail.fa`.

For the two sequences that passed, the annotation is available in the
output `my3.vadr.pass.tbl` file and for the sequence that failed the
annotation is in the `my3.vadr.fail.tbl` file.

`my.vadr.pass.tbl`: (with the middle of the table for each sequence removed for brevity)
```
>Feature MT159720.1
266	21555	gene
			gene	ORF1ab
266	13468	CDS
13468	21555
			product	ORF1ab polyprotein
			exception	ribosomal slippage
			protein_id	MT159720.1_1
266	13483	CDS
			product	ORF1a polyprotein
			protein_id	MT159720.1_2
266	805	mat_peptide
			product	leader protein
			protein_id	MT159720.1_1

...snip...

28274	29533	gene
			gene	N
28274	29533	CDS
			product	nucleocapsid phosphoprotein
			protein_id	MT159720.1_11
29558	29674	gene
			gene	ORF10
29558	29674	CDS
			product	ORF10 protein
			protein_id	MT159720.1_12
29609	29644	stem_loop
			note	Coronavirus 3' UTR pseudoknot stem-loop 1
29629	29657	stem_loop
			note	Coronavirus 3' UTR pseudoknot stem-loop 2
29728	29768	stem_loop
			note	Coronavirus 3' stem-loop II-like motif (s2m)
>Feature MT308693.1
217	21506	gene
			gene	ORF1ab
217	13419	CDS
13419	21506
			product	ORF1ab polyprotein
			exception	ribosomal slippage
			protein_id	MT308693.1_1
217	13434	CDS
			product	ORF1a polyprotein
			protein_id	MT308693.1_2
217	756	mat_peptide
			product	leader protein
			protein_id	MT308693.1_1

...snip...

28225	29484	gene
			gene	N
28225	29484	CDS
			product	nucleocapsid phosphoprotein
			protein_id	MT308693.1_11
29509	29625	gene
			gene	ORF10
29509	29625	CDS
			product	ORF10 protein
			protein_id	MT308693.1_12
29560	29595	stem_loop
			note	Coronavirus 3' UTR pseudoknot stem-loop 1
29580	29608	stem_loop
			note	Coronavirus 3' UTR pseudoknot stem-loop 2
29679	29719	stem_loop
			note	Coronavirus 3' stem-loop II-like motif (s2m)

```

`my.vadr.fail.tbl` (with the middle removed for brevity):
```
>Feature MT159720.1/1406-G-to-T
266	21555	gene
			gene	ORF1ab
266	13468	CDS
13468	21555
			product	ORF1ab polyprotein
			exception	ribosomal slippage
			protein_id	MT159720.1/1406-G-to-T_1
266	13483	CDS
			product	ORF1a polyprotein
			protein_id	MT159720.1/1406-G-to-T_2
266	805	mat_peptide
			product	leader protein
			protein_id	MT159720.1/1406-G-to-T_1

...snip...

29629	29657	stem_loop
			note	Coronavirus 3' UTR pseudoknot stem-loop 2
29728	29768	stem_loop
			note	Coronavirus 3' stem-loop II-like motif (s2m)

Additional note(s) to submitter:
ERROR: CDS_HAS_STOP_CODON: (ORF1ab polyprotein) in-frame stop codon exists 5' of stop position predicted by homology to reference [revised to 266..1408 (stop shifted 20147 nt)]
ERROR: CDS_HAS_STOP_CODON: (ORF1ab polyprotein) stop codon in protein-based alignment [stop codon(s) end at position(s) 1143]
ERROR: CDS_HAS_STOP_CODON: (ORF1a polyprotein) in-frame stop codon exists 5' of stop position predicted by homology to reference [revised to 266..1408 (stop shifted 12075 nt)]
ERROR: CDS_HAS_STOP_CODON: (ORF1a polyprotein) stop codon in protein-based alignment [stop codon(s) end at position(s) 1408]
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (leader protein) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp2) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp3) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp4) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (3C-like proteinase) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp6) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp7) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp8) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp9) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp10) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (RNA-dependent RNA polymerase) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (helicase) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (3'-to-5' exonuclease) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (endoRNAse) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (2'-O-ribose methyltransferase) mat_peptide may not be translated because its parent CDS has a problem
ERROR: PEPTIDE_TRANSLATION_PROBLEM: (nsp11) mat_peptide may not be translated because its parent CDS has a problem
```

Feature table format is described at https://www.ncbi.nlm.nih.gov/Sequin/table.html.

Note that the end of the `fail.tbl` file lists ERRORs for
`MT159720.1/1406-G-to-T`, the third sequence in the input file, which
is identical to the first one `MT159720.1` with position `1406`
changed from a `G` to a `T` to purposefully introduce an early stop
codon for purposes of this example.  Early stop codons are one reason
a sequence can fail. Note the `CDS_HAS_STOP_CODON` errors at the end
of the feature table. The `PEPTIDE_TRANSLATION_PROBLEM` occur for the
mature peptide features which are derived from the two CDS that have
errors.

The annotation information is also available in other files with
different formats, such as the `my3/my3.vadr.ftr` file, which may be
easier to parse for some applications.  For more information on how to
interpret these results and files, including file formats, see the
vadr documentation pages, linked to from
[here](https://github.com/ncbi/vadr/blob/master/README.md#vadr-documentation-),
or the VADR 1.0 paper ([reference below](#reference)).

### <a name="exampleoptions"></a>Explanation of options used in example command

The options used in the above command are the recommended set of
options for SARS-CoV-2 annotation because they are currently (as of
April 13, 2021) being used by NCBI sequence indexers when they evaluate
an incoming SARS-CoV-2 sequence submission.  The options are each briefly
explained in the table below. More information can be found
[here](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#v-annotatepl-command-line-options),
and the `-r` and `-s` options are explained more below the table as well.

|option|explanation|
|------|-----------|
|`--split` | split input file into chunks of about 300Kb and run each chunk separately (300Kb can be changed to `<n>` by adding option `--nkb <n>`| 
|`--cpu 8` | for input sequence files > 300Kb, run multi-threaded by parallelizing across up to 8 CPU workers (8 can be changed to `<n1>` with `--cpu <n1>`, 300Kb can be changed to `<n>` by adding option `--nkb <n>`), requires `--split`|
|`--glsearch` | use the glsearch program from the FASTA package for the alignment stage, not cmalign, reducing required memory |
|`-s`| turn on the seed acceleration heuristic: use the max length ungapped region from blastn to seed the alignment |
|`-r`| turn on the replace-N strategy: replace stretches of Ns with expected nucleotides, where possible |
|`--nomisc` | specify that features for failing sequences not be changed to misc_features in the output .tbl file |
| `--mkey sarcov2` | use the model files with prefix `sarscov2` in the directory from `--mdir` |
|`--lowsim5term 2` | set the minimum length for an alert related to sequence of low similarity to the RefSeq at the 5' sequence end to `2` nt |
|`--lowsim3term 2` | set the minimum length for an alert related to sequence of low similarity to the RefSeq at the 3' sequence end to `2` nt |
| `--alt_fail lowscore,fstukcnf,insertnn,deletinn` | specify that lowscore, frameshift (fstukcnf) alerts and large insertions and deletions (insertnn,deletinn) cause a sequence to fail | 
| `--mdir /usr/local/vadr-models-sarscov2-1.2-2` | specify that the models to use are in directory /usr/local/vadr-models-sarscov2-1.2-2 |

### <a name="exampleoptions"></a>The `-r` option

The `-r` option replaces stretches of Ns in the input sequences with
the expected nucleotides from the RefSeq.  Be cautious, as this
strategy actually replaces Ns in your sequence prior to determination
of annotation. If this is not what you want to do, then do not use
`-r`. Using `-r` is the current (as of May 7, 2020) practice for NCBI
indexers analyzing incoming SARS-CoV-2 sequences, which is why it is
included as a recommended option here. By doing this the Ns are
assumed to be the 'expected' sequence in the corresponding regions for
purposes of annotation.  More information on `-r`, including
information on other related options is
[here](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#-v-annotatepl-options-related-to-replacing-ns-with-expected-nucleotides).

The second sequence in the `sars-cov2.3.fa` file includes 344 Ns,
most of which are contained within consecutive stretches of 36 and 290 Ns in two
regions, from sequence positions 11487-11522 and 19237-19526.
With the `-r` option, `v-annotate.pl` replaces the Ns in these two stretches with the
corresponding 'expected' nucleotides from the NC_045512 RefSeq, and then determines annotation
with that doctored sequence. Some information on the Ns in each sequence including on those that were replaced is output to a file with suffix `.rpn` 
(format described [here](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#explanation-of-rpn-suffixed-output-files)).
For the example above, the `my3.vadr.rpn` file looks like this (scroll to right to see full file):
```
#seq  seq                       seq                   num_Ns  num_Ns  fract_Ns  ngaps  ngaps  ngaps    ngaps    ngaps      nnt      nnt  replaced_coords      
#idx  name                      len  model      p/f      tot      rp        rp    tot    int     rp  rp-full  rp-part  rp-full  rp-part  seq(S),mdl(M),#rp(N);
#---  ----------------------  -----  ---------  ----  ------  ------  --------  -----  -----  -----  -------  -------  -------  -------  ---------------------
1     MT159720.1              29882  NC_045512  PASS       0       0         -      0      0      0        0        0        0        0  -                    
2     MT308693.1              29788  NC_045512  PASS     344     326     0.948      2      2      2        2        0      326        0  S:11487..11522,M:11536..11571,N:36/36;S:19237..19526,M:19286..19575,N:290/290;
3     MT159720.1/1406-G-to-T  29882  NC_045512  FAIL       0       0         -      0      0      0        0        0        0        0  -                    
```

If we run the above command without `-r`, the Ns are not replaced and
the `MT308693.1` sequence fails because the N regions trigger
alerts/errors to be reported. Specifically, the following three errors
are reported in the `fail.tbl` file, amongst other
`PEPTIDE_TRANSLATION_PROBLEM` errors for mature peptides (not shown):

```
ERROR: LOW_FEATURE_SIMILARITY: (ORF1ab) region within annotated feature lacks significant similarity [36 nt overlap b/t low similarity region (11487..11522) and annotated feature (217..21506), strand: +]
ERROR: LOW_FEATURE_SIMILARITY: (ORF1ab) region within annotated feature lacks significant similarity [290 nt overlap b/t low similarity region (19237..19526) and annotated feature (217..21506), strand: +]
ERROR: INDEFINITE_ANNOTATION_END: (ORF1ab polyprotein) protein-based alignment does not extend close enough to nucleotide-based alignment 3' endpoint [2271 > 8 (strand:+ CM:21506 blastx:21506 - 2271, valid stop codon in CM prediction)]
```

Note that the regions that are causing the `LOW_FEATURE_SIMILARITY`
errors are stretches of Ns. Using `-r` allows some sequences like this that
only fail due to the Ns to pass, and sometimes changes their
annotation to be more accurate (based on the assumption that the replaced Ns
represent the expected nucleotides at the corresponding positions).

### <a name="exampleoptions"></a>The `-s` option

The `-s` option speeds up `v-annotate.pl` by identifying the maximum
length ungapped alignment region using blastn, and fixing that part of
the alignment and only using a more expensive alignment program
(glsearch or cmalign) for the remainder of the sequence.
This heuristic works particularly well for many SARS-CoV-2 sequences
that are highly similar (\~99% identical) to the RefSeq NC_045512.  If
we run the above example command without `-s`, it would require about 30 
seconds per sequence instead of less than ten seconds per sequence. When
`-s` is used, an additional output file with suffix `.sda` is output
(format described [here](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#explanation-of-sda-suffixed-output-files)).
More information on `-s`, including information on other related
options is
[here](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#v-annotatepl-options-related-to-blastn-derived-seeded-alignment-acceleration).

## <a name="extended"> Identifying and annotating *Coronaviridae* sequences other than SARS-CoV-2 using a larger VADR model library

The command above will only compare your input sequences to the four 
models described above (NC_045512,
NC_045512-del28254, NC_045512-MW422255, and NC_045512-MW809059). If you want to annotate
`v-annotate.pl` to perform the additional step of checking if each
input sequence is more similar to SARS-CoV-2 or to a different
*Coronaviridae* RefSeq, or if your input file contains non-SARS-CoV-2
*Coronaviridae* sequences, you can download a different model file that includes
the four SARS-CoV-2 models and 54 other *Coronaviridae* RefSeqs (v1.2-2, gzipped tarball) from
[here](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/coronaviridae/1.2-2/vadr-models-corona-1.2-2dev2.tar.gz).
After downloading and unpacking that model set, 
change the `--mkey` option in the example
command above from

`--mkey sarscov2`

to

`--mkey corona`

But be aware that changing this option will result in slower running times.

## <a name="build"> Building new *Coronaviridae* models

You can use VADR's `v-build.pl` program to build additional models of 
*Coronaviridae* GenBank sequences. More information is [here](https://github.com/ncbi/vadr/blob/master/documentation/build.md).

---
## <a name="docs"> Additional VADR documentation

* [VADR README](https://github.com/ncbi/vadr/blob/master/README.md#top)
* [VADR installation instructions](https://github.com/ncbi/vadr/blob/master/documentation/install.md#top)
  * [Installation using `vadr-install.sh`](https://github.com/ncbi/vadr/blob/master/documentation/install.md#install)
  * [Setting environment variables](https://github.com/ncbi/vadr/blob/master/documentation/install.md#environment)
  * [Verifying successful installation](https://github.com/ncbi/vadr/blob/master/documentation/install.md#tests)
  * [Further information](https://github.com/ncbi/vadr/blob/master/documentation/install.md#further)
* [`v-build.pl` example usage and command-line options](https://github.com/ncbi/vadr/blob/master/documentation/build.md#top)
  * [`v-build.pl` example usage](https://github.com/ncbi/vadr/blob/master/documentation/build.md#exampleusage)
  * [`v-build.pl` command-line options](https://github.com/ncbi/vadr/blob/master/documentation/build.md#options)
  * [Building a VADR model library](https://github.com/ncbi/vadr/blob/master/documentation/build.md#library)
  * [How the VADR 1.0 model library was constructed](https://github.com/ncbi/vadr/blob/master/documentation/build.md#1.0library)
* [`v-annotate.pl` example usage, command-line options and alert information](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#top)
  * [`v-annotate.pl` example usage](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#exampleusage)
  * [`v-annotate.pl` command-line options](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#options)
  * [Basic Information on `v-annotate.pl` alerts](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#alerts)
  * [Additional information on `v-annotate.pl` alerts](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#alerts2)
* [VADR output file formats](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#top)
  * [VADR output files created by all VADR scripts](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#generic)
  * [`v-build.pl` output files](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#build)
  * [`v-annotate.pl` output files](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#annotate)
  * [VADR `coords` coordinate string format](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#coords)
  * [VADR sequence naming conventions](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#seqnames)

---
## Reference <a name="reference"></a>
* The recommended citation for using VADR is:
  Alejandro A Schäffer, Eneida L Hatcher, Linda Yankie, Lara Shonkwiler,
  J Rodney Brister, Ilene Karsch-Mizrachi, Eric P Nawrocki; VADR:
  validation and annotation of virus sequence submissions to
  GenBank. BMC Bioinformatics 21, 211
  (2020). https://doi.org/10.1186/s12859-020-3537-3

---
#### Questions, comments, feature or model requests? Send a mail to eric.nawrocki@nih.gov.
