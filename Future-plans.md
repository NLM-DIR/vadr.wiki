### Switch from parsing Entrez-fetched GenBank flat file to get model info, to parsing Entrez-fetched feature table to get model info
Mature peptides:
  * these are on the protein feature table they pertain to, so for CDS `C` from nucleotide record `N` I need to find the `protein_id` `P` for `C` and fetch and parse that feature table too to get mature peptide info
  * add parent info to model info output files, instead of inferring it; parent's of mature peptides is relevant `C`
  * consider outputting feature table with mature peptides on protein records as main feature table output file, or as another file in addition to nucleotide-only feature tables currently created

### Make changes based on my new understanding of the CDS:gene special relationship
  * if I switch to parsing feature table as input, need to infer which gene corresponds to which CDS (unless gene qualifier is already on the CDS in the feature table file (though this is rare, ex: KR350192.1), which only happens if mapping gene to CDS by overlap is ambiguous (need to find out the rules how gene is mapped to CDS by overlap))
  * current plan is to store each CDS' gene qualifier in the model info file, and then always output gene qualifier on CDS features in output feature table (although this is still up in the air because Linda needs to confirm she can remove unnecessary gene qualifiers on CDS (that can be mapped unambiguously by overlap) in gbench, if she can't this strategy may not be a good one)
