You can download pre-built models to use to validate and annotate
virus sequences or cox1 gene sequences as listed
below. ***Importantly***, to use a set of models other than the
default set that is installed with VADR, you will need to use either
the `--mdir` and `--mkey` options to `v-annotate.pl` as shown in the
SARS-CoV-2 example on this [page](https://github.com/NLM-DIR/vadr/wiki/Coronavirus-annotation), or with some combination of the `-m`, `-a`,
`-i`, `-n`, and `-x` options. Those options are described more
[here](https://github.com/NLM-DIR/vadr/blob/master/documentation/annotate.md#v-annotatepl-options-related-to-model-files).

By default, the `vadr-install.sh` script in VADR 1.8 downloads and
installs nine of these model libraries: `calici`, `flavi`, `zika`,
`corona`, `sarscov2`, `flu`, `rsv`, `mpxv` and `ebola` (to install only
some of them, see
[here](https://github.com/NLM-DIR/vadr/blob/master/documentation/install.md#models-install)).
The `calici` library is the default set of models (in `$VADRMODELDIR`).
The sections below say which version of each library VADR 1.8 installs.

Each library's `CURRENT` FTP directory linked below holds the version
of the models that VADR 1.8 installs.

---
Models developed at NLM/NCBI:

* [SARS-CoV-2 and other *Coronaviridae* RefSeq models](#corona)
* [Influenza models](#flu)
* [Mpox virus (MPXV) models](#mpxv)
* [RSV models](#rsv)
* [Norovirus and other *Caliciviridae* RefSeq models](#calici)
* [Dengue virus and other *Flaviviridae* RefSeq models](#flavi)
* [Zika virus models](#zika)
* [Ebolavirus models](#ebola)
* [Metazoan Cytochrome c oxidase I (COX1) models models](#cox1)

Models developed in collaboration with the Greninger Lab, Univ of Washington:

* [Human enterovirus (EV) models](#ev)
* [Human rhinovirus (HRV) models](#hrv)
* [Hepatitis A virus (HAV) models](#hav)
* [Measles virus (MeV) models](#mev)
* [Mumps virus (MuV) models](#muv)
* [Rubella virus (RuV) models](#ruv)
* [Seasonal human coronavirus (HCoV) models](#hcov)
* [Human parainfluenza (HPIV) models](#hpiv)
* [Human metapneumovirus (HMPV) models](#hmpv)
* [Herpes Simplex Virus (HSV-1 and HSV-2) models](#hsv)

---
## <a name="corona"></a>**SARS-CoV-2 and other *Coronaviridae* RefSeq VADR models**

* See the [SARS-CoV-2 instruction page](https://github.com/NLM-DIR/vadr/wiki/Coronavirus-annotation) for instructions and example usage.
* [FTP page with current SARS-CoV-2 model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/sarscov2/CURRENT)
* [FTP page with current *Coronaviridae* model file (includes the current SARS-CoV-2 model) gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/coronaviridae/CURRENT)
* [SARS-CoV-2 model bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-sarscov2) (includes set 1.2-1 (March 2021) and later)
* [*Coronaviridae* model bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-corona) (includes set 1.2-1 (March 2021) and later)
* VADR 1.8 installs version 1.6.3-1 of both the SARS-CoV-2 (`sarscov2`) and the *Coronaviridae* (`corona`) models.
---
## <a name="flu"></a>**Influenza virus (flu) VADR models**

* See the [flu instruction page](https://github.com/NLM-DIR/vadr/wiki/Influenza-annotation) for instructions and example usage.
* [FTP page with current flu model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/flu/CURRENT)
* [Bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-flu) for these models
* VADR 1.8 installs version 1.7-2 of these models.

---
## <a name="mpxv"></a>**Mpox virus (MPXV) VADR models**

* See the [Mpox virus instruction page](https://github.com/NLM-DIR/vadr/wiki/Mpox-virus-annotation) for instructions and example usage.
* [FTP page with current MPXV model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/mpxv/CURRENT)
* [Bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-mpxv) for these models
* VADR 1.8 installs version 1.7-2 of these models (four models, one per clade). Earlier VADR versions installed the single-model 1.4.2-1 version.

---
## <a name="rsv"></a>**Respiratory syncytial virus (RSV) VADR models**

* See the [RSV instruction page](https://github.com/NLM-DIR/vadr/wiki/RSV-annotation) for instructions and example usage.
* [FTP page with current RSV model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/rsv/CURRENT)
* [Bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-rsv) for these models
* VADR 1.8 installs version 1.7-1 of these models.
* [A tutorial on building an RSV model library](https://github.com/NLM-DIR/vadr/blob/master/documentation/advbuild.md#top)

---
## <a name="calici"></a>**Norovirus and other *Caliciviridae* RefSeq VADR models**
* ***THIS SET OF MODELS IS INSTALLED WITH VADR*** (VADR 1.8 installs version 1.7-2) and is referred
  to in the documentation as the "default" set of models
* these models are currently used to validate and annotate incoming Norovirus sequence submissions to GenBank
  using the following options:

  ```
  v-annotate.pl --split --cpu 1 -r --group Norovirus --nomisc --noprotid <fasta-file-to-annotate> <output-directory-to-create>
  ```

* [GenBank version history](https://github.com/NLM-DIR/vadr/wiki/Norovirus-dengue-and-COX1-version-history#norovirus) of the VADR versions, models and options used for norovirus

* ***Previously*** (v 1.1.3 and earlier) the default set of models included both *Caliciviridae* and *Flaviviridae* models, but 
  as of v1.2 they are split into two model sets, although both are installed by the VADR installation script.
* [FTP page with current model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/caliciviridae/CURRENT)
* [Bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-calici) for these models (includes set 1.2-1 (March 2021) and later)
* [this link](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/CURRENT/vadr-models-1.0-1.tar.gz)
  will download the specific set of models
  (vadr-models-1.0-1.tar.gz) used in the [manuscript describing VADR
  v1.0](https://doi.org/10.1186/s12859-020-3537-3). The construction of the v1.0 set of models is detailed
  [here](https://github.com/NLM-DIR/vadr/blob/vadr-1.0/documentation/build.md#how-the-vadr-10-model-library-was-constructed-)

---
## <a name="flavi"></a>**Dengue virus and other *Flaviviridae* RefSeq VADR models**
* ***THIS SET OF MODELS IS INSTALLED WITH VADR*** (VADR 1.8 installs version 1.7-3)
* these models are currently used to validate and annotate incoming Dengue virus sequence submissions to GenBank
  using the following options:

  ```
  v-annotate.pl --split --cpu 1 -r --group Dengue --nomisc --noprotid --mkey flavi <fasta-file-to-annotate> <output-directory-to-create>
  ```

* For dengue virus, versions 1.7-3 and 1.2-1 of these models are identical, so dengue sequences get the same
  results with either; the differences affect other flaviviruses (hepatitis C and West Nile virus) only. See the
  note in the `CURRENT` FTP directory below. GenBank's dengue submission processing uses version 1.2-1.
* VADR 1.8 and later will not run with versions 1.7-1 or 1.7-2 of these models
  (they give some HCV `mat_peptide` features a parent that is not a CDS). Use version 1.7-3 instead, or 1.2-1.
* [GenBank version history](https://github.com/NLM-DIR/vadr/wiki/Norovirus-dengue-and-COX1-version-history#dengue) of the VADR versions, models and options used for dengue virus

* ***Previously*** (v 1.1.3 and earlier) the default set of models included both *Caliciviridae* and *Flaviviridae* models, but 
  as of v1.2 they are split into two model sets, although both are installed by the VADR installation script.
  To use the *Flaviviridae* model set, you'll need to use the `--mkey flavi` option with `v-annotate.pl`.
* [FTP page with current model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/flaviviridae/CURRENT)
* [Bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-flavi) for these models (includes set 1.2-1 (March 2021) and later)

---

## <a name="zika"></a>**Zika virus VADR models**

* See the [Zika virus instruction page](https://github.com/NLM-DIR/vadr/wiki/Zika-virus-annotation) for instructions and example usage.
* [FTP page with current Zika model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/zika/CURRENT)
* [Bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-zika) for these models
* Requires VADR v1.7.1 or later. VADR 1.8 installs version 1.7.1-2 of these models.

---

## <a name="ebola"></a>**Ebolavirus VADR models**

* See the [ebolavirus instruction page](https://github.com/NLM-DIR/vadr/wiki/Ebolavirus-annotation) for instructions.
* Six models, one per *Orthoebolavirus* species: Zaire (Ebola virus, `NC_002549`), Sudan (`NC_006432`),
  Taï Forest (`NC_014372`), Bundibugyo (`KC545396`), Reston (`NC_004161`) and Bombali (`NC_039345`).
  All six models have group `Ebola`; the subgroup is the species. Marburg virus and other filoviruses
  are not included.
* In tests on 738 GenBank ebolavirus genomes, 697 (94.4%) passed (see the `README.md` in the model tarball
  for the results per species).
* [FTP page with current ebolavirus model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/ebola/CURRENT)
* [Bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-ebola) for these models
* VADR 1.8 installs version 1.7-3 of these models (documentation changes only; the models are identical to 1.7-2).
* ***These models need a lot of memory: about 22 GB of RAM for each CPU used by `v-annotate.pl`.***
  See the instruction page.

---

## <a name="ev"></a>**Human enterovirus (EV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for EV see the Greninger lab [EV model github repo](https://github.com/greninger-lab/vadr-models-ev).

---

## <a name="hrv"></a>**Human rhinovirus (HRV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for HRV see the Greninger lab [HRV model github repo](https://github.com/greninger-lab/vadr-models-hrv).

---

## <a name="hav"></a>**Hepatitis A virus (HAV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for HAV see the Greninger lab [HAV model github repo](https://github.com/greninger-lab/vadr-models-hav).

---

## <a name="mev"></a>**Measles virus (MeV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for MeV see the Greninger lab [MeV model github repo](https://github.com/greninger-lab/vadr-models-mev).
* Some of the files in this repository are stored with [Git LFS](https://git-lfs.com/). To get them with `git clone`, install Git LFS first;
  without it, those files (e.g. `mev.cm`) are small placeholder files and the models will not work. Alternatively, download the model
  tarball from the repository's [Releases page](https://github.com/greninger-lab/vadr-models-mev/releases), which includes the full files.

---

## <a name="muv"></a>**Mumps virus (MuV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for MuV see the Greninger lab [MuV model github repo](https://github.com/greninger-lab/vadr-models-muv).
* Some of the files in this repository are stored with [Git LFS](https://git-lfs.com/). To get them with `git clone`, install Git LFS first;
  without it, those files (e.g. `muv.cm`) are small placeholder files and the models will not work. Alternatively, download the model
  tarball from the repository's [Releases page](https://github.com/greninger-lab/vadr-models-muv/releases), which includes the full files.

---

## <a name="ruv"></a>**Rubella virus (RuV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for RuV see the Greninger lab [RuV model github repo](https://github.com/greninger-lab/vadr-models-ruv).

---

## <a name="hcov"></a>**Seasonal human coronavirus (HCoV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for HCoV see the Greninger lab [HCoV model github repo](https://github.com/greninger-lab/vadr-models-hcov).

---

## <a name="hpiv"></a>**Human parainfluenza virus (HPIV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for HPIV see the Greninger lab [HPIV model github repo](https://github.com/greninger-lab/vadr-models-hpiv).
 
---

## <a name="hmpv"></a>**Human metapneumovirus (HMPV) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jeffrey Furlong and Stephanie Goya in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for HMPV see the Greninger lab [HMPV model github repo](https://github.com/greninger-lab/vadr-models-hmpv).

---
## <a name="hsv"></a>**Herpes Simplex Virus (HSV-1 and HSV-2) models, from the Greninger Lab, Univ of Washington**
* These models were created by Jaydee Sereewit (HSV-1) and Jeffrey Furlong (HSV-2) in Alex Greninger's lab at University of Washington, Seattle.
* For instructions on downloading and using these models for HSV-1 or HSV-2 annotation see the Greninger lab [HSV model github repo](https://github.com/greninger-lab/vadr-models-hsv).

---

## <a name="cox1"></a>**Metazoan Cytochrome c oxidase I (COX1) VADR models**
* [FTP page with current model file gzipped tarball](https://ftp.ncbi.nlm.nih.gov/pub/nawrocki/vadr-models/cox1/CURRENT)
* these models are not installed by `vadr-install.sh`; download them from the FTP page above.
* these models are currently used to validate and annotate incoming cox1 (nucleotide) sequence submissions to GenBank
  using the following options:

  ```
  v-annotate.pl --split --cpu 4 -r --xmaxdel 3 --xmaxins 3 --mkey cox1 --alt_pass lowcovrg --alt_fail fstlocfi,fstlocft --fstminnti 5 --fstminntt 5 --nomisc --noprotid --noflank --xsub <cox1-models-dir-path>/cox1.phy.xsub --mdir <cox1-models-dir-path> <fasta-file-to-annotate> <output-directory-to-create>
  ```

* the `00README.txt` file included in the tarball of models lists an older
  command whose options (`--xlongest`, `--fstminnt`, and the `fsthicnf` and `fstlocnf` alert codes) do not
  work with current versions of VADR; use the command above instead.
* [GenBank version history](https://github.com/NLM-DIR/vadr/wiki/Norovirus-dengue-and-COX1-version-history#cox1) of the VADR versions, models and options used for COX1
* [Bitbucket repo](https://bitbucket.org/nawrockie/vadr-models-cox1) for these models (includes set 1.2-1 (March 2021) and later)
* these models are currently in testing for analyzing metazoan cox1
  sequence submissions to GenBank
* these models were built from alignments instead of single
  RefSeqs. The alignments are included in Stockholm format in the tarballs as `.stk` files.
      
---
#### Questions, comments, feature or model requests? Send a mail to eric.nawrocki@nih.gov.
