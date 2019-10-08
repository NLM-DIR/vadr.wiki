- column explanations for .tbl files in README.txt or other documentation
- Infernal 1.1.3 release

- consider making minimum bit score for coverage stage - 10 bits? (example: KX452047.1 has a 7 bit hit that causes DUPLICATE_REGIONS and DISCONTINUOUS_REGIONS but may be spurious). I'm really not sure if this is a good idea or not, I rarely see false DUPLICATE_REGIONS and DISCONTINUOUS_REGIONS alerts.

Possible new alerts:
- identify when more than one hit in coverage stage spans a feature, possibly with 0 nt in between boundaries of the two hits (example: GM009366.1)
