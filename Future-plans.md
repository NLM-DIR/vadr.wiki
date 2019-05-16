### Switch from parsing Entrez-fetched GenBank flat file to get model info, to parsing Entrez-fetched feature table to get model info
Mature peptides:
  * these are on the protein feature table they pertain to, so for CDS `C` from nucleotide record `N` I need to find the `protein_id` `P` for `C` and fetch and parse that feature table too to get mature peptide info
  * add parent info to model info output files, instead of inferring it; parent's of mature peptides is relevant `C`
  * consider outputting feature table with mature peptides on protein records as main feature table output file, or as another file in addition to nucleotide-only feature tables currently created

### Make changes based on my new understanding of the CDS:gene special relationship
  * if I switch to parsing feature table as input, need to infer which gene corresponds to which CDS (unless gene qualifier is already on the CDS in the feature table file (though this is rare, ex: KR350192.1), which only happens if mapping gene to CDS by overlap is ambiguous (need to find out the rules how gene is mapped to CDS by overlap))
  * current plan is to store each CDS' gene qualifier in the model info file, and then always output gene qualifier on CDS features in output feature table (although this is still up in the air because Linda needs to confirm she can remove unnecessary gene qualifiers on CDS (that can be mapped unambiguously by overlap) in gbench, if she can't this strategy may not be a good one)

### Remove 'duplicate' feature concept
  * I currently only use this for gene:CDS and I think the original motivation for it is now gone. The original motivation was to make a 'gene' coordinates in the output feature table match the duplicate 'CDS' coordinates (CDS and gene features are duplicates if they have the same exact nucleotide positions), when a 'CDS' had an early stop, because a while back I was modifying the CDS stop position in the feature table output file if an early stop was found.
  * consider adding 'sibling' concept for features that have some type of special relationship like this, to map genes to CDS due to the special relationship described above, or alternatively I could just create the 'gene' qualifier in a gene's sibling CDS and place it in the model info file.

### Restrict models used to specific groups
  * ? Add `--gonly` (?) option that requires `--group` to only use models in model file in group
  * With `-i`, only do classification step with models listed in info file, using cmfetch somehow

### All qualifiers from minfo file should go into output feature table, all features too?