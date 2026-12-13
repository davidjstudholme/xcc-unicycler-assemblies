# Historical hybrid assemblies of *Xanthomonas campestris*

This repository preserves Unicycler assembly records for 13 NCPPB and WHRI isolates.

- [Original command record](command.txt): read identifiers, long-read filtering and Unicycler 0.5.1 commands.
- [Scripts](scripts/): accompanying code.
- Isolate-named directories contain the retained assembly records.

## Related resources

- [Central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes): assembly selection, accession reconciliation and research exclusions.
- [Greer et al. Xcc phylogeny](https://github.com/davidjstudholme/greer-et-al-xcc-phylogeny): related phylogenomic research.

These are historical outputs, not necessarily the currently selected assemblies. Consult the central catalogue for provenance and research exclusions before reuse. Matching isolate names alone do not establish sequence identity. The original commands contain machine-specific paths.

## Historical Exeter sequencing records

[Exeter project 10225](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/exeter-10225) includes labels matching eight outputs in [command.txt](command.txt). WHRI 10007A, 10018A, 10022A, 8892A and 8978 match the 48-library V0078 preparation sheet. NCPPB 464, 983 and 2970 match numeric labels in both V0078 and V0086. Only the first group has a matching NEBNext Ultra II FS preparation record in this archive. The SRA inputs in the commands remain the primary record for these assemblies.

A shared isolate number cannot establish FASTQ identity. See the [sequencing methods guide](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/SEQUENCING_METHODS.md) for the scope of each preparation record.
