## [How to annotate influenza virus sequences with VADR](#howto)

## [Example annotation of flu sequences](#example)
 * [How to interpret VADR alert and error messages](#howtointerpret)
 * [Explanation of options used in example annotation](#exampleoptions)

## [Influenza VADR model library](#flumodel)
 * [Most of the flu VADR models are based on FLAN reference sequences](#flan)
 * [Changes made to covariance models (`flu.cm`)](#changescm)

## [Version history for GenBank submission processing](#versions)

## [Additional VADR documentation](#docs)

## [References](#reference)

---
## <a name="howto"></a>How to annotate influenza virus sequences with VADR:

The steps below explain how to use VADR for flu sequence validation and
annotation. Testing of VADR for flu is still ongoing and these recommendations are subject to change.

**As of September 3, 2026, GenBank uses VADR to automatically process flu
sequence submissions**, as it does for
[SARS-CoV-2](https://github.com/NLM-DIR/vadr/wiki/Coronavirus-annotation),
[norovirus and dengue virus](https://github.com/NLM-DIR/vadr/wiki/Norovirus-dengue-and-COX1-version-history). Flu submissions were previously validated
and annotated using the [FLAN annotation
tool](https://www.ncbi.nlm.nih.gov/genomes/FLU/annotation/); a comparison of the
two found that VADR and FLAN give identical results on most flu sequences
([Calhoun *et al.*, Database 2024](https://doi.org/10.1093/database/baae091)).
The VADR version and models used for submission processing are listed in the
[version history](#versions) below. 

Steps for using VADR for flu annotation:

1. Download and install the latest version of VADR (v1.7 or later), following the
   instructions on this [page](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md).
   Alternatively, you can use one of the StaPH-B VADR
   docker images created by Curtis Kapsak (docker image name:
   `staphb/vadr`), available on
   [dockerhub](https://hub.docker.com/r/staphb/vadr/tags) and
   [quay](https://quay.io/repository/staphb/vadr?tab=tags). The
   [README files for the docker images are here](https://github.com/StaPH-B/docker-builds/tree/master/build-files/vadr).
   Use an image with VADR 1.7 or later.
 
2. The `vadr-install.sh` script installs the current flu VADR models
   (version 1.7-2 for VADR 1.8) in the directory
   `$VADRINSTALLDIR/vadr-models-flu`. If you installed VADR that way,
   use that directory as `<flu-models-dir-path>` in step 4. Otherwise,
   download the latest flu VADR models (version 1.7-2 gzipped
   tarball) from
   [here](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/flu/1.7-2/vadr-models-flu-1.7-2.tar.gz),
   unpack them (e.g. `tar xfz <tarball.gz>`). Note the path to the
   directory name created (`<flu-models-dir-path>`) for step 4.
   (If you are using a docker image that includes the
   flu VADR models, you can skip this step.)

3. <a name="trim"> Remove terminal ambiguous nucleotides from your
   input fasta sequence file using the `fasta-trim-terminal-ambigs.pl`
   script in `$VADRSCRIPTSDIR/miniscripts/`. GenBank processing of
   viral sequences typically includes removing ambiguous nucleotides from
   the beginning and ends of sequences, and also removing sequences
   that are less than 60nt (after trimming).

   ***WARNING: the `fasta-trim-terminal-ambigs.pl` script will not
   exactly reproduce the trimming that the GenBank pipeline does in
   some rare cases, but should fix the large majority of the
   discrepancies you might see between local VADR results and GenBank
   results.***

   To remove terminal ambiguous nucleotides from your sequence file
   `<input-fasta-file>` and to remove short sequences to create a new trimmed file
   `<trimmed-fasta-file>`, execute:

```
$VADRSCRIPTSDIR/miniscripts/fasta-trim-terminal-ambigs.pl --minlen 60 <input-fasta-file> > <trimmed-fasta-file>
```        

4. Run the `v-annotate.pl` program on an input trimmed fasta file with
   flu sequences using the recommended command and options
   below (the command is long so you will likely have to scroll to the right to view the entire command).

```
v-annotate.pl --split --cpu 4 -r --atgonly --xnocomp --nomisc --forcegene --alt_fail extrant5,extrant3 --mkey flu --mdir <flu-models-dir-path> <fasta-file-to-annotate> <output-directory-to-create>
```

---
## <a name="example">Example annotation of flu sequences

This section shows output from an example `v-annotate.pl` annotation of three
flu sequences from GenBank using the above command and options.

The fasta file of those three sequences can be downloaded
[here](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/flu/pretrim.flu.3.fa).

(A similar example for norovirus sequences, which may contain more details on certain aspects, is [here](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#v-annotatepl-example-usage-).)

For this example, VADR 1.8 is installed in `/usr/local/vadr-install-1.8`,
the flu model directory is in `/usr/local/vadr-models-flu-1.7-2`
and the `pretrim.flu.3.fa` sequence file is in the current directory. We will create a new file
`flu.3.fa` with trimmed sequences in the next step. 

As explained [above](#trim), remove terminal ambiguous nucleotides and sequences that are shorter than 60nt
with the command:

```
$VADRSCRIPTSDIR/miniscripts/fasta-trim-terminal-ambigs.pl --minlen 60 pretrim.flu.3.fa > flu.3.fa
```

Next, to annotate the trimmed sequences using the above
`v-annotate.pl` options for flu, run the following command (scroll to the
right to see full command), which will create a new directory called
`my3` into which VADR output files will be written.

```
v-annotate.pl --split --cpu 8 -r --atgonly --xnocomp --nomisc --forcegene --alt_fail extrant5,extrant3 --mkey flu --mdir /usr/local/vadr-models-flu-1.7-2 flu.3.fa my3
```

The options used are explained [further below](#exampleoptions).

When you execute the above command, you should see output similar to the following block that lists relevant environment variable values, and input arguments and options:
```
# v-annotate.pl :: classify and annotate sequences using a model library
# VADR 1.8 (Dec 2026)
# - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# date:              Wed Dec  9 19:23:49 2026
# $VADRBIOEASELDIR:  /usr/local/vadr-install-1.8/Bio-Easel
# $VADRBLASTDIR:     /usr/local/vadr-install-1.8/ncbi-blast/bin
# $VADREASELDIR:     /usr/local/vadr-install-1.8/infernal/binaries
# $VADRINFERNALDIR:  /usr/local/vadr-install-1.8/infernal/binaries
# $VADRMODELDIR:     /usr/local/vadr-install-1.8/vadr-models-calici
# $VADRSCRIPTSDIR:   /usr/local/vadr-install-1.8/vadr
#
# sequence file:                                                                      flu.3.fa
# output directory:                                                                   my3
# only consider ATG a valid start codon:                                              yes [--atgonly]
# specify that alert codes in <s> cause FAILure:                                      extrant5,extrant3 [--alt_fail]
# .cm, .minfo, blastn .fa files in $VADRMODELDIR start with key <s>, not 'vadr':      flu [--mkey]
# model files are in directory <s>, not in $VADRMODELDIR:                             /usr/local/vadr-models-flu-1.7-2 [--mdir]
# in feature table for failed seqs, never change feature type to misc_feature:        yes [--nomisc]
# in feature table, add 'gene' qualifiers in model info file to CDS and mat_peptide:  yes [--forcegene]
# turn off composition-based for blastx statistics with -comp_based_stats 0:          yes [--xnocomp]
# replace stretches of Ns with expected nts, where possible:                          yes [-r]
# split input file into chunks, run each chunk separately:                            yes [--split]
# parallelize across <n> CPU workers (requires --split or --glsearch):                8 [--cpu]
# - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

Next, `v-annotate.pl` will output information as it proceeds through different steps of the analysis:
```
# Validating input                                                                                          ... done. [    0.2 seconds]
# Splitting sequence file into chunks to run independently in parallel on 8 processors                      ... done. [    0.1 seconds]
# Executing 3 scripts in parallel on 8 processors to process 3 partition(s) of all 3 sequence(s)            ... 
#	   3 of    3 jobs finished (0.0 minutes spent waiting)
# done. [    5.3 seconds]
# Merging and finalizing output                                                                             ... done. [    0.1 seconds]
```

With the `--split --cpu 8` options, the input fasta script is split up
into chunks and runs `v-annotate.pl` separately on those chunks on 8
different CPUs in parallel. When all sequences are finished processing
the main script merges the output together.

The `v-annotate.pl` output then includes a summary of the classification of sequences, and the alerts reported:
```
# Summary of classified sequences:
#
#                                      num   num   num
#idx  model      group      subgroup  seqs  pass  fail
#---  ---------  ---------  --------  ----  ----  ----
1     AY191501   fluB-seg6  -            1     1     0
2     CY005979   fluA-seg4  H13          1     1     0
3     NC_036618  fluD-seg4  -            1     1     0
#---  ---------  ---------  --------  ----  ----  ----
-     *all*      -          -            3     3     0
-     *none*     -          -            0     0     0
#---  ---------  ---------  --------  ----  ----  ----
#
# Summary of reported alerts:
#
#     alert     causes   short                   per    num   num  non-   seqs   seqs  long
#idx  code      failure  description            type  cases  seqs  fatal  fail  alone  description
#---  --------  -------  ------------------  -------  -----  ----  -----  ----  -----  -----------
1     cdsstopn  yes      CDS_HAS_STOP_CODON  feature      1     1  mnf:1     0      0  in-frame stop codon exists 5' of stop position predicted by homology to reference
2     cdsstopp  yes      CDS_HAS_STOP_CODON  feature      1     1  mnf:1     0      0  stop codon in protein-based alignment
#---  --------  -------  ------------------  -------  -----  ----  -----  ----  -----  -----------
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
# per-sequence tabular classification summary file saved in:      my3.vadr.sqc
# per-model tabular summary file saved in:                        my3.vadr.mdl
# per-sequence tabular annotation summary file saved in:          my3.vadr.sqa
# per-feature tabular summary file saved in:                      my3.vadr.ftr
# per-CDS protein validation hit tabular summary file saved in:   my3.vadr.fcd
# per-model-segment tabular summary file saved in:                my3.vadr.sgm
# per-alert tabular summary file saved in:                        my3.vadr.alt
# alert count tabular summary file saved in:                      my3.vadr.alc
# alignment doctoring tabular summary file saved in:              my3.vadr.dcr
# replaced stretches of Ns summary file (-r) saved in:            my3.vadr.rpn
#
# All output files created in directory ./my3/
#
# Elapsed time:  00:00:05.77
#                hh:mm:ss
# 
[ok]
```

Note that all the output files will be in the newly created `my3` directory.
The `Summary of classified sequences` listed that all three sequences passed.
The file `my3.vadr.pass.list` lists the three sequences that passed:
```
MF147925.1
MH606682.1
ON166841.1
```
and `my3.vadr.fail.list` is empty because no sequences failed.

Also, FASTA-formatted sequence files for each the passing and failing
sequences are `my3.vadr.pass.fa` and `my3.vadr.fail.fa` (here
`my3.vadr.fail.fa` is empty).

For the three sequences that passed, the annotation is available in the
output `my3.vadr.pass.tbl` file. Sequences that fail would have their
annotation in the `my3.vadr.fail.tbl` file, followed by a list of
the ERRORs that caused them to fail (here `my3.vadr.fail.tbl` is empty).

Here is the `my3.vadr.pass.tbl` file:

```
>Feature MF147925.1
42	1739	gene
			gene	HA
42	1739	CDS
			product	hemagglutinin
			gene	HA
			function	receptor binding and fusion protein
			protein_id	MF147925.1_1
42	95	sig_peptide
			gene	HA
			protein_id	MF147925.1_1
96	1067	mat_peptide
			product	HA1
			gene	HA
			protein_id	MF147925.1_1
1068	1736	mat_peptide
			product	HA2
			gene	HA
			protein_id	MF147925.1_1
>Feature MH606682.1
35	337	gene
			gene	NB
35	337	misc_feature
			note	similar to NB protein
42	1442	gene
			gene	NA
42	1442	CDS
			product	neuraminidase
			gene	NA
			protein_id	MH606682.1_1
>Feature ON166841.1
<1	1936	gene
			gene	HEF
<1	1936	CDS
			product	hemagglutinin-esterase precursor
			gene	HEF
			codon_start	2
			protein_id	ON166841.1_1
```

Feature table format is described at https://www.ncbi.nlm.nih.gov/WebSub/html/help/feature-table.html.

Because of the `--forcegene` option, each CDS, sig_peptide and
mat_peptide feature includes a `gene` qualifier.

The `Summary of reported alerts` lists two alerts, `cdsstopn` and
`cdsstopp` (both CDS_HAS_STOP_CODON), which are fatal alerts (`causes
failure` is `yes`), but the `non-fatal` column (`mnf:1`) and the
`seqs fail` column (`0`) show that in this example neither alert caused
a sequence to fail. The `my3.vadr.alt` file shows that both alerts are
for the NB protein CDS of `MH606682.1` and that neither is fatal (`no`
in the `fail` column) (scroll to the right to see the full lines):

```
#      seq                   ftr   ftr         ftr  alert           alert                      seq  seq         mdl  mdl  alert 
#idx   name        model     type  name        idx  code      fail  description             coords  len      coords  len  detail
#----  ----------  --------  ----  ----------  ---  --------  ----  ------------------  ----------  ---  ----------  ---  ------
# 
2.1.1  MH606682.1  AY191501  CDS   NB_protein    2  cdsstopn  no    CDS_HAS_STOP_CODON  227..229:+    3  239..241:+    3  in-frame stop codon exists 5' of stop position predicted by homology to reference [TGA, shifted S:108,M:108]
2.1.2  MH606682.1  AY191501  CDS   NB_protein    2  cdsstopp  no    CDS_HAS_STOP_CODON  227..229:+    3  239..241:+    3  stop codon in protein-based alignment [-]
```

The NB protein coding region has a stop codon 108 nucleotides
earlier than expected. In the flu models, the influenza B segment 6
NB gene and CDS (from model `AY191501`) are non-essential features
(`misc_not_failure:"1"` in the `flu.minfo` file; see
[here](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#mnf)),
so instead of causing `MH606682.1` to fail, these alerts cause the NB
CDS to be annotated as a `misc_feature` with the note `similar to NB
protein` in the `pass.tbl` file above. (With versions of the flu
models before 1.6.3-2, `MH606682.1` failed because of these two
alerts.) To investigate issues like these further, it can be helpful
to add the `--keep` option to `v-annotate.pl` which results in
additional output files being created, including alignment files.

A VADR alert or ERROR doesn't necessarily mean that there is a
problem with a sequence. Many are meant to highlight potential
problems for manual review or regions of interest to the user.

The annotation information is also available in other files with
different formats, such as the `my3/my3.vadr.ftr` file, which may be
easier to parse for some applications.

### <a name="howtointerpret"></a>How to interpret VADR alert/error messages and other output

For examples of alerts/errors and more information on how to interpret the
VADR output related to those alerts in the output feature tables, `.alt.list`
file and the GenBank submission portal detailed error report `.tsv`
files, see [this vadr documentation page](https://github.com/NLM-DIR/vadr/blob/master/documentation/alerts.md).

See the vadr [README documentation
section](https://github.com/NLM-DIR/vadr/blob/master/README.md#vadr-documentation-)
for more information on how to interpret VADR results and output,
including information on file formats. 

You can find information on two papers on VADR ([below](#reference)).

### <a name="exampleoptions"></a>Explanation of options used in example command

The options used in the above command are the recommended set of
options for flu annotation. The options are each briefly
explained in the table below. More information can be found
[here](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#v-annotatepl-command-line-options),


|option|explanation|
|------|-----------|
|`--split` | split input file into chunks of about 300Kb and run each chunk separately (300Kb can be changed to `<n>` by adding option `--nkb <n>`| 
|`--cpu 8` | for input sequence files > 300Kb, run multi-threaded by parallelizing across up to 8 CPU workers (8 can be changed to `<n1>` with `--cpu <n1>`), requires `--split`|
|`-r`| turn on the replace-N strategy: replace stretches of Ns with expected nucleotides, where possible |
|`--atgonly`| specify that 'ATG' is the only start codon that should be considered valid |
|`--xnocomp` | turn off composition-based stats for blastx, which seems to increase the length of flu blastx alignments in some cases |
|`--nomisc` | specify that features for failing sequences not be changed to `misc_feature`s in the output .tbl file |
|`--alt_fail extrant5,extrant3` | specify that `extrant5` and `extrant3` alerts which are reported when one or more additional nucleotides compared with the reference is detected at the 5' or 3' ends, cause a sequence to fail |
|`--forcegene` | in the feature table, add `gene` qualifiers from the model info file to CDS and mat_peptide features, which are normally omitted |
| `--mkey flu` | use the model files with prefix `flu` in the directory from `--mdir` |
| `--mdir /usr/local/vadr-models-flu-1.7-2` | specify that the models to use are in directory /usr/local/vadr-models-flu-1.7-2 |

The `-r` option is also used for SARS-CoV-2 annotation with VADR, for more information on the option in that context, see
this [page](https://github.com/NLM-DIR/vadr/wiki/Coronavirus-annotation#the--r-option)

---
## <a name="flumodel"></a>Influenza VADR model library

As of October 8, 2026, the VADR model library for flu annotation
 ([`vadr-models-flu-1.7-2` model
file](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/flu/1.7-2/vadr-models-flu-1.7-2.tar.gz))
includes 70 flu models covering influenza A, B, C and D types.
For each type/segment/subtype, the table below lists the accessions the models are derived from (70 total accessions) and the gene and CDS product names for each.

| type | seg | subtype    | accession  | gene       | CDS product |
| ---- | --- | ---------- | ---------- | ---------- | ---------- |
| A    | 1   | -          | [`CY002079.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY002079.1), [`CY103881.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY103881.1), [`CY125942.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY125942.1) | PB2        | polymerase PB2 |
| A    | 2   | -          | [`CY003646.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY003646.1), [`CY103882.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY103882.1), [`CY125943.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY125943.1) | PB1, PB1-F2 | polymerase PB1, PB1-F2 protein |
| A    | 3   | -          | [`CY003645.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY003645.1), [`CY103883.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY103883.1), [`CY125944.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY125944.1) | PA, PA-X   | polymerase PA, PA-X protein |
| A    | 4   | H1         | [`CY000449.2`](https://www.ncbi.nlm.nih.gov/nuccore/CY000449.2) | HA         | hemagglutinin |
| A    | 4   | H2         | [`CY003907.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY003907.1) | HA         | hemagglutinin |
| A    | 4   | H3         | [`CY002000.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY002000.1) | HA         | hemagglutinin |
| A    | 4   | H4         | [`CY004847.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY004847.1) | HA         | hemagglutinin |
| A    | 4   | H5         | [`DQ864721.1`](https://www.ncbi.nlm.nih.gov/nuccore/DQ864721.1) | HA         | hemagglutinin |
| A    | 4   | H6         | [`DQ376635.1`](https://www.ncbi.nlm.nih.gov/nuccore/DQ376635.1) | HA         | hemagglutinin |
| A    | 4   | H7         | [`CY006037.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY006037.1) | HA         | hemagglutinin |
| A    | 4   | H8         | [`CY005970.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY005970.1) | HA         | hemagglutinin |
| A    | 4   | H9         | [`CY004642.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY004642.1) | HA         | hemagglutinin |
| A    | 4   | H10        | [`CY006001.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY006001.1) | HA         | hemagglutinin |
| A    | 4   | H11        | [`CY006005.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY006005.1) | HA         | hemagglutinin |
| A    | 4   | H12        | [`CY006008.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY006008.1) | HA         | hemagglutinin |
| A    | 4   | H13        | [`CY005979.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY005979.1) | HA         | hemagglutinin |
| A    | 4   | H14        | [`M35997.1`](https://www.ncbi.nlm.nih.gov/nuccore/M35997.1) | HA         | hemagglutinin |
| A    | 4   | H15        | [`CY006034.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY006034.1) | HA         | hemagglutinin |
| A    | 4   | H16        | [`AY684891.1`](https://www.ncbi.nlm.nih.gov/nuccore/AY684891.1) | HA         | hemagglutinin |
| A    | 4   | H17        | [`CY103884.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY103884.1) | HA         | hemagglutinin |
| A    | 4   | H18        | [`CY125945.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY125945.1) | HA         | hemagglutinin |
| A    | 4   | H19        | [`ON637239.1`](https://www.ncbi.nlm.nih.gov/nuccore/ON637239.1) | HA         | hemagglutinin |
| A    | 5   | -          | [`CY006079.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY006079.1), [`CY103885.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY103885.1), [`CY125946.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY125946.1) | NP         | nucleocapsid protein |
| A    | 6   | N1         | [`CY002538.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY002538.1) | NA         | neuraminidase |
| A    | 6   | N2         | [`CY002010.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY002010.1) | NA         | neuraminidase |
| A    | 6   | N3         | [`CY005890.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY005890.1) | NA         | neuraminidase |
| A    | 6   | N4         | [`CY005359.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY005359.1) | NA         | neuraminidase |
| A    | 6   | N5         | [`CY004429.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY004429.1) | NA         | neuraminidase |
| A    | 6   | N6         | [`CY005641.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY005641.1) | NA         | neuraminidase |
| A    | 6   | N7         | [`CY004435.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY004435.1) | NA         | neuraminidase |
| A    | 6   | N8         | [`CY004056.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY004056.1) | NA         | neuraminidase |
| A    | 6   | N9         | [`CY004131.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY004131.1) | NA         | neuraminidase |
| A    | 6   | N10        | [`CY103886.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY103886.1) | NA         | neuraminidase |
| A    | 6   | N11        | [`CY125947.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY125947.1) | NA         | neuraminidase-like protein |
| A    | 7   | -          | [`CY002009.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY002009.1), [`CY103887.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY103887.1), [`CY125948.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY125948.1) | M2, M1     | matrix protein 2, matrix protein 1 |
| A    | 8   | -          | [`CY002284.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY002284.1), [`CY103888.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY103888.1), [`CY125949.1`](https://www.ncbi.nlm.nih.gov/nuccore/CY125949.1) | NEP, NS1   | nuclear export protein, nonstructural protein 1 |
| | | | | | |
| B    | 1   | -          | [`EF626642.1`](https://www.ncbi.nlm.nih.gov/nuccore/EF626642.1) | PB1        | polymerase PB1 |
| B    | 2   | -          | [`AY504599.1`](https://www.ncbi.nlm.nih.gov/nuccore/AY504599.1) | PB2        | polymerase PB2 |
| B    | 3   | -          | [`EF626633.1`](https://www.ncbi.nlm.nih.gov/nuccore/EF626633.1) | PA         | polymerase PA |
| B    | 4   | -          | [`AF387493.1`](https://www.ncbi.nlm.nih.gov/nuccore/AF387493.1) | HA         | hemagglutinin |
| B    | 5   | -          | [`EF626631.1`](https://www.ncbi.nlm.nih.gov/nuccore/EF626631.1) | NP         | nucleoprotein |
| B    | 6   | -          | [`AY191501.1`](https://www.ncbi.nlm.nih.gov/nuccore/AY191501.1) | NB, NA     | NB protein, neuraminidase |
| B    | 7   | -          | [`AY504605.1`](https://www.ncbi.nlm.nih.gov/nuccore/AY504605.1) | M1, BM2    | matrix protein 1, BM2 protein |
| B    | 8   | -          | [`AY504614.1`](https://www.ncbi.nlm.nih.gov/nuccore/AY504614.1) | NEP, NS1   | nuclear export protein, nonstructural protein 1 |
| | | | | | |
| C    | 1   | -          | [`NC_006307.2`](https://www.ncbi.nlm.nih.gov/nuccore/NC_006307.2) | PB2        | polymerase PB2 |
| C    | 2   | -          | [`NC_006308.2`](https://www.ncbi.nlm.nih.gov/nuccore/NC_006308.2) | PB1        | polymerase PB1 |
| C    | 3   | -          | [`NC_006309.2`](https://www.ncbi.nlm.nih.gov/nuccore/NC_006309.2) | P3         | polymerase P3 |
| C    | 4   | -          | [`NC_006310.2`](https://www.ncbi.nlm.nih.gov/nuccore/NC_006310.2) | HE         | hemagglutinin-esterase |
| C    | 5   | -          | [`NC_006311.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_006311.1) | NP         | nucleoprotein |
| C    | 6   | -          | [`NC_006312.2`](https://www.ncbi.nlm.nih.gov/nuccore/NC_006312.2) | M1, CM2    | matrix protein 1, CM2 protein |
| C    | 7   | -          | [`NC_006306.2`](https://www.ncbi.nlm.nih.gov/nuccore/NC_006306.2) | NEP, NS1   | nonstructural protein 2, nonstructural protein 1 |
| | | | | | |
| D    | 1   | -          | [`NC_036616.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_036616.1) | PB2        | polymerase PB2 |
| D    | 2   | -          | [`NC_036615.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_036615.1) | PB1        | polymerase PB1 |
| D    | 3   | -          | [`NC_036619.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_036619.1) | P3         | polymerase 3 |
| D    | 4   | -          | [`NC_036618.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_036618.1) | HEF        | hemagglutinin-esterase precursor |
| D    | 5   | -          | [`NC_036617.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_036617.1) | NP         | nucleoprotein |
| D    | 6   | -          | [`NC_036620.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_036620.1) | P42        | P42        |
| D    | 7   | -          | [`NC_036621.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_036621.1) | NS2, NS1   | nonstructural protein 2, nonstructural protein 1 |

### <a name="flan"></a>Most of the flu VADR models are based on FLAN reference sequences

For many years prior to September 2026, influenza sequence
submissions to GenBank were automatically processed by
[FLAN](https://www.ncbi.nlm.nih.gov/genomes/FLU/annotation/) (FLu
ANotation tool), with reference [below](#reference). The VADR flu
models (v1.7-2) were derived from the FLAN reference sequences with
some changes and additions to improve VADR performance. There is more
information on this in the `00NOTES.txt` and
`mapping-flan-to-genbank/00NOTES.txt` files included in the
`vadr-models-flu-1.7-2.tar.gz` gzipped tarball. [Calhoun *et al.*,
Database 2024](https://doi.org/10.1093/database/baae091) describes how the
VADR flu models were created based on FLAN, and compares flu annotation
results using the two tools.

### <a name="changescm"></a>Changes made to covariance models (`flu.cm`)

For two models, additional steps (besides running VADR's `v-build.pl`
program) were needed to create optimally performing covariance models in the `flu.cm`
file. The model tarball file includes the two `.stk` files used to
build those models. These alignments were used as input the the
`cmbuild` program of Infernal to create the models in `flu.cm`:

| alignment file | explanation | 
| -------------- | ----------- | 
| `CY006079.2.stk` | training alignment used to build the CY006079 (fluA-seg5) model in flu.cm. Includes 2 sequences CY006079.1 and CY006079.1-1542-ins-a, which is identical to CY006079.1 with an insertion of a single 'a' after position 1542. Building a model from this two sequence alignment instead of only CY006079 results in a model less likely to get spurious alerts related to the stop codon of the NP CDS. |
| `CY005970.2.stk` | training alignment used to build the CY005970 (fluA-seg4) model in flu.cm. Includes 2 sequences CY005970.1 and CY005970.1-g1719a-1721del, which is identical to CY005970.1 with a substitution at position 1719 ('a' for 'g') and a deletion at position 1721. Building a model from this two sequence alignment instead of only CY005970 results in a model less likely to give an alert for an invalid stop codon (e.g. LC339539.1). |

---

## <a name="docs"> Additional VADR documentation

* [VADR README](https://github.com/NLM-DIR/vadr/blob/master/README.md#top)
* [VADR installation instructions](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md#top)
  * [Installation using `vadr-install.sh`](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md#install)
  * [Setting environment variables](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md#environment)
  * [Verifying successful installation](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md#tests)
  * [Further information](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md#further)
* [`v-build.pl` example usage and command-line options](https://github.com/NLM-DIR/vadr/blob/master/documentation/build.md#top)
  * [`v-build.pl` example usage](https://github.com/NLM-DIR/vadr/blob/master/documentation/build.md#exampleusage)
  * [`v-build.pl` command-line options](https://github.com/NLM-DIR/vadr/blob/master/documentation/build.md#options)
  * [Building a VADR model library](https://github.com/NLM-DIR/vadr/blob/master/documentation/build.md#library)
  * [How the VADR 1.0 model library was constructed](https://github.com/NLM-DIR/vadr/blob/master/documentation/build.md#1.0library)
* [`v-annotate.pl` example usage, command-line options and alert information](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#top)
  * [`v-annotate.pl` example usage](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#exampleusage)
  * [`v-annotate.pl` command-line options](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#options)
  * [Basic Information on `v-annotate.pl` alerts](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#alerts)
  * [Additional information on `v-annotate.pl` alerts](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#alerts2)
* [***Advanced tutorial: building an RSV model library***](https://github.com/NLM-DIR/vadr/blob/master/documentation/advbuild.md#top)
* [Explanations and examples of `v-annotate.pl` detailed alert and error messages](https://github.com/NLM-DIR/vadr/blob/master/documentation/alerts.md#top)
  * [Output fields with detailed alert and error messages](https://github.com/NLM-DIR/vadr/blob/master/documentation/alerts.md#files)
  * [Explanation of sequence and model coordinate fields in `.alt` files](https://github.com/NLM-DIR/vadr/blob/master/documentation/alerts.md#coords)
  * [`toy50` toy model used in examples of alert messages](https://github.com/NLM-DIR/vadr/blob/master/documentation/alerts.md#toy)
  * [Examples of different alert types and corresponding `.alt` output](https://github.com/NLM-DIR/vadr/blob/master/documentation/alerts.md#examples)
  * [Posterior probability annotation in VADR output Stockholm alignments](https://github.com/NLM-DIR/vadr/blob/master/documentation/alerts.md#pp)
* [VADR output file formats](https://github.com/NLM-DIR/vadr/blob/master/documentation/formats.md#top)
  * [VADR output files created by all VADR scripts](https://github.com/NLM-DIR/vadr/blob/master/documentation/formats.md#generic)
  * [`v-build.pl` output files](https://github.com/NLM-DIR/vadr/blob/master/documentation/formats.md#build)
  * [`v-annotate.pl` output files](https://github.com/NLM-DIR/vadr/blob/master/documentation/formats.md#annotate)
  * [VADR `coords` coordinate string format](https://github.com/NLM-DIR/vadr/blob/master/documentation/formats.md#coords)
  * [VADR sequence naming conventions](https://github.com/NLM-DIR/vadr/blob/master/documentation/formats.md#seqnames)
* [Available VADR model files (github wiki)](https://github.com/NLM-DIR/vadr/wiki/Available-VADR-model-files)
* [SARS-CoV-2 annotation (github wiki)](https://github.com/NLM-DIR/vadr/wiki/Coronavirus-annotation)
* [Rfam-based structural annotation of a viral genome sequence for use with VADR (github wiki)](https://github.com/NLM-DIR/vadr/wiki/Rfam-based-structural-annotation-of-a-viral-genome-sequence)
* [Development notes and instructions (github wiki)](https://github.com/NLM-DIR/vadr/wiki/Development-notes-and-instructions)

---

---

## <a name="versions"> Version history for GenBank submission processing

Dates are **deployment dates** -- when the build became live for GenBank
submission processing -- which are not always the date the build was made.
Version histories for the other viruses GenBank processes automatically are
[here](https://github.com/NLM-DIR/vadr/wiki/Coronavirus-annotation#versions)
(SARS-CoV-2) and [here](https://github.com/NLM-DIR/vadr/wiki/Norovirus-dengue-and-COX1-version-history) (norovirus, dengue, COX1).

|date            | vadr version | models version | command-line options | models | notes |
|----------------|--------------|----------------|----------------------|--------|-------|
|Sep 3, 2026     | ***[1.7](https://github.com/NLM-DIR/vadr/tree/vadr-1.7)*** | ***[1.7-1](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/flu/1.7-1/)*** | `--split --cpu 4 -r --mkey flu --atgonly --alt_fail extrant5,extrant3 --xnocomp --nomisc --forcegene` | 48 fluA, 8 fluB, 7 fluC, 7 fluD | first version; GenBank begins automated VADR processing of flu submissions | <a name="build697"></a>
|Oct 8, 2026     | ***[1.7.3](https://github.com/NLM-DIR/vadr/tree/vadr-1.7.3)*** | ***[1.7-2](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/flu/1.7-2/)*** | unchanged | 48 fluA, 8 fluB, 7 fluC, 7 fluD | adds a protein to the fluA segment 6 (N2 neuraminidase) blastx library, fixing false-positive *indf3pst* alerts on a rare C-terminal NA tail variant | <a name="build709"></a>

## Reference <a name="reference"></a>
* The following article describes using VADR for influenza annotation, and compares VADR and FLAN results:
  Vincent C Calhoun, Eneida L Hatcher, Linda Yankie, Eric P Nawrocki; *Influenza sequence validation and annotation using VADR.* Database, Volume 2024, baae091 (2024)
  https://doi.org/10.1093/database/baae091

* The recommended citation for using VADR is:
  Alejandro A Schäffer, Eneida L Hatcher, Linda Yankie, Lara Shonkwiler,
  J Rodney Brister, Ilene Karsch-Mizrachi, Eric P Nawrocki; *VADR:
  validation and annotation of virus sequence submissions to
  GenBank.* BMC Bioinformatics 21, 211
  (2020). https://doi.org/10.1186/s12859-020-3537-3

* The following article describes changes made to VADR for faster SARS-CoV-2 annotation, including the `-r` option:
  Eric P Nawrocki; *Faster SARS-CoV-2 sequence validation and annotation for GenBank using VADR.* NAR Genom Bioinform. Vol 5, Issue 1 (2023)
  https://doi.org/10.1093/nargab/lqad002

* FLAN reference: Bao Y, Bolotov P, Dernovoy D, Kiryutin B, Tatusova T. *FLAN: a web server for influenza virus genome annotation.* Nucleic Acids Res. 2007 Jul;35(Web Server issue):W280-4. doi:10.1093/nar/gkm354. Epub 2007 Jun 1. PMID: 17545199; PMCID: PMC1933127.

---
#### Questions, comments, feature or model requests? Send a mail to eric.nawrocki@nih.gov.

