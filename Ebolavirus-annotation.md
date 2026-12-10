## [How to annotate ebolavirus sequences with VADR](#howto)

## [Ebolavirus VADR models](#ebolamodel)

## [Additional VADR documentation](#docs)

## [References](#reference)

---
## <a name="howto"></a>How to annotate ebolavirus sequences with VADR:

The steps below explain how to use VADR for ebolavirus sequence
validation and annotation. These are only recommendations, and they
are subject to change.

**GenBank is not currently using VADR to automatically process
ebolavirus sequence submissions like it does for
[SARS-CoV-2](https://github.com/NLM-DIR/vadr/wiki/Coronavirus-annotation)**.
GenBank ebolavirus sequence submissions are still all manually
reviewed, but curators may use VADR, with the options in step 4 below,
as part of their analysis.

***WARNING: these models need a lot of memory. `v-annotate.pl` needs
about 22 GB of RAM to annotate an ebolavirus genome on a single CPU,
and roughly another 22 GB for each additional CPU used with
`--split --cpu <n>`.***

Steps for using VADR for ebolavirus annotation:

1. Download and install VADR 1.7.3 or later (VADR 1.8 or later is
   recommended), following the instructions on this
   [page](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md).

2. The `vadr-install.sh` script for VADR 1.8 installs the ebolavirus
   models (version 1.7-3) in the directory
   `$VADRINSTALLDIR/vadr-models-ebola`. If you installed VADR 1.8 that
   way, use that directory as `<ebola-models-dir-path>` in step 4.
   Otherwise, download the models (version 1.7-3, gzipped tarball) from
   [here](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/ebola/1.7-3/vadr-models-ebola-1.7-3.tar.gz),
   unpack them (e.g. `tar xfz <tarball.gz>`), and note the path to the
   directory created (`<ebola-models-dir-path>`) for step 4.

3. <a name="trim"></a>Remove terminal ambiguous nucleotides from your
   input fasta sequence file using the `fasta-trim-terminal-ambigs.pl`
   script in `$VADRSCRIPTSDIR/miniscripts/`. GenBank processing of
   viral sequences typically removes ambiguous nucleotides from the
   beginning and end of each sequence, so trimming them first makes
   your local VADR results more consistent with GenBank's:

```
$VADRSCRIPTSDIR/miniscripts/fasta-trim-terminal-ambigs.pl <input-fasta-file> > <trimmed-fasta-file>
```

4. Run the `v-annotate.pl` program on the trimmed fasta file using the
   recommended command and options below (about 22 GB of RAM):

```
v-annotate.pl --split --cpu 1 -r --nomisc --ncf drop --mkey ebola --mdir <ebola-models-dir-path> <fasta-file-to-annotate> <output-directory-to-create>
```

   To run on `<n>` CPUs instead, replace `--cpu 1` with `--cpu <n>`,
   but make sure you have about `<n>` * 22 GB of RAM available.

### <a name="exampleoptions"></a>Explanation of options

|option|explanation|
|------|-----------|
|`--split` | split input file into chunks of about 300Kb and run each chunk separately |
|`--cpu 1` | run on 1 CPU worker; with `--cpu <n>`, parallelize across up to `<n>` CPU workers, each of which needs about 22 GB of RAM with these models |
|`-r`| replace stretches of Ns with expected nucleotides, where possible, before annotation. The model package's `README.md` says this option is important for good results with these models |
|`--nomisc` | specify that features for failing sequences not be changed to `misc_feature`s in the output .tbl file |
|`--ncf drop` | alerts for non-coding features never cause a sequence to fail (VADR 1.8 and later). The ebola models have no non-coding features, so this has no effect with them; it is included to match the options GenBank uses. With VADR 1.7.3, remove it |
| `--mkey ebola` | use the model files with prefix `ebola` in the directory from `--mdir` |
| `--mdir <ebola-models-dir-path>` | specify the directory the models are in |

The `-r` option is also used for SARS-CoV-2 annotation with VADR; for
more information on it, see this
[page](https://github.com/NLM-DIR/vadr/wiki/Coronavirus-annotation#the--r-option).

---
## <a name="ebolamodel"></a>Ebolavirus VADR models

The VADR model library for ebolavirus annotation
([`vadr-models-ebola-1.7-3` model
file](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/ebola/1.7-3/vadr-models-ebola-1.7-3.tar.gz))
includes six models, one per *Orthoebolavirus* species:

| model | species | length (nt) |
|-------|---------|-------------|
| [`NC_002549`](https://www.ncbi.nlm.nih.gov/nuccore/NC_002549.1) | Zaire (Ebola virus) | 18,959 |
| [`NC_006432`](https://www.ncbi.nlm.nih.gov/nuccore/NC_006432.1) | Sudan | 18,875 |
| [`NC_014372`](https://www.ncbi.nlm.nih.gov/nuccore/NC_014372.1) | Taï Forest | 18,935 |
| [`KC545396`](https://www.ncbi.nlm.nih.gov/nuccore/KC545396.1) | Bundibugyo | 18,939 |
| [`NC_004161`](https://www.ncbi.nlm.nih.gov/nuccore/NC_004161.1) | Reston | 18,891 |
| [`NC_039345`](https://www.ncbi.nlm.nih.gov/nuccore/NC_039345.1) | Bombali | 19,043 |

All six models have group `Ebola`, and the subgroup is the species
(`Zaire`, `Sudan`, `TaiForest`, `Bundibugyo`, `Reston` or `Bombali`).
`v-annotate.pl` classifies each input sequence to the best-matching
model, so the model chosen is effectively the species call.
Marburg virus and other filoviruses are not included.

In tests on 738 GenBank ebolavirus genomes (all six species), 697
(94.4%) passed; the `README.md` file in the model tarball gives the
results per species.

The glycoprotein (GP) CDS features of these models carry the exception
`ribosomal slippage`, per GenBank.

The `README.md` and `RELEASE-NOTES.txt` files in the model tarball
have more details. The model source files are also available in the
[`vadr-models-ebola` repository](https://bitbucket.org/nawrockie/vadr-models-ebola).

---
## <a name="docs"></a>Additional VADR documentation

* [VADR README](https://github.com/NLM-DIR/vadr/blob/master/README.md#top)
* [VADR installation instructions](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md#top)
* [`v-annotate.pl` example usage, command-line options and alert information](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#top)
* [Explanations and examples of `v-annotate.pl` detailed alert and error messages](https://github.com/NLM-DIR/vadr/blob/master/documentation/alerts.md#top)
* [VADR output file formats](https://github.com/NLM-DIR/vadr/blob/master/documentation/formats.md#top)
* [Available VADR model files (github wiki)](https://github.com/NLM-DIR/vadr/wiki/Available-VADR-model-files)

---
## References <a name="reference"></a>

* The recommended citation for using VADR is:
  Alejandro A Schäffer, Eneida L Hatcher, Linda Yankie, Lara Shonkwiler,
  J Rodney Brister, Ilene Karsch-Mizrachi, Eric P Nawrocki; *VADR:
  validation and annotation of virus sequence submissions to
  GenBank.* BMC Bioinformatics 21, 211
  (2020). https://doi.org/10.1186/s12859-020-3537-3

---
#### Questions, comments, feature or model requests? Send a mail to eric.nawrocki@nih.gov.
