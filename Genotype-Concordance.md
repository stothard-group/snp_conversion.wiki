This tool determines the concordance of variants between a VCF genotype file and a SNP panel file (both Illumina and Affymetrix), using previously computed variant position files. Note that genotype_concordance must be run on individual SNP panel files.

```
usage: snp_conversion genotype_concordance [-h] --snp-panel SNP_PANEL
                                           --panel-type
                                           {TOP,FWD,AB,PLUS,DESIGN,LONG,AFFY}
                                           --vcf VCF [--conversion CONVERSION]
                                           --assembly ASSEMBLY --species
                                           SPECIES [--filter-vcf]
                                           [--qual QUAL] [--filter FILTER]
                                           [--output OUTPUT]
                                           [--output-type {basic,tabular,pretty}]
                                           [-v] [--extract-discordant]
                                           [-t THREADS]
```
Required options: `--snp-panel`, `--panel-type`, `--vcf`, `--assembly`, `--species`

## Input Files

### SNP Panel File

The SNP panel file can be in either Illumina or Affymetrix format. For Illumina,
 the file can be in 'Long' format or any of the matrix formats. The program then
 converts the data to PLUS format (either Illumina or Affymetrix) prior to the 
 concordance analysis. While the program will do this for you with any type of 
 allowed input, **it is strongly recommended that you perform this 
 conversion separately prior to running genotype_concordance.py, by using the 
 convert_file utility within the snp_conversion program.** This is because 
 conversion can be a memory- and time-intensive process, and if the 
 concordance analysis is stopped for any reason, conversion will need to be 
 redone. 
 
 The SNP panel file may contain positions and samples not found in the VCF file.

For more information on the SNP panel input formats, see the [Input Files](https://github.com/stothard-group/snp_conversion/wiki/Input-Files) page.

### VCF File

The VCF file can be compressed with zip, gzip, or bzip2, or can be in a
native, uncompressed format. The path to the VCF file must be specified with 
`--vcf-file`. The VCF file may contain positions and samples not found in the 
SNP panel file. 

## Genotype Conversion Files

The genotype_concordance tool requires genotype conversion file information to be specified with the `--conversion`, `--species`, and `--assembly` options. See [Genotype Conversion Files](https://github.com/stothard-group/snp_conversion/wiki/Genotype-Conversion-Files) for information.

## Options

```
  --snp-panel SNP_PANEL
                        Name or path to the SNP panel file. Can be any
                        Illumina or Affymetrix format
  --panel-type {TOP,FWD,AB,PLUS,DESIGN,LONG,AFFY}
                        Type of panel file: 'TOP', 'FWD', 'AB', 'PLUS',
                        'DESIGN', 'LONG', 'AFFY'
  --vcf VCF             Name or path to the VCF file
  --conversion CONVERSION
                        Directory containing genotype conversion key files
                        (default directory: variant_position_files)
  --assembly ASSEMBLY   Assembly name (use conversion_list tool for all
                        available choices)
  --species SPECIES     Species name (use conversion_list tool for all
                        available choices)
  --filter-vcf          [Optional] Use this flag to specify that the VCF file
                        should be filtered on QUAL and/or FILTER values. Must
                        be used in conjunction with --qual and/or --filter
                        parameters
  --qual QUAL           [Optional] Only perform concordance analysis using
                        variants with QUAL scores higher than this value. Must
                        be used in conjunction with the --filter-vcf flag
  --filter FILTER       [Optional] Only perform concordance analysis using
                        variants with these value(s) in the FILTER field. Can
                        be a single value or a comma-separated list. Must be
                        used in conjunction with --filter-vcf flag
  --output OUTPUT       [Optional] Output prefix to append to
                        '_metastatistics.txt' and '_statistics.txt' files
                        (default: 'concordance')
  --output-type {basic,tabular,pretty}
                        [Optional] Type of output for statistics file: basic
                        (tsv, stats only), tabular (tsv with extra info),
                        pretty (nice formatting) (default: tabular)
  -v, --verbose-logging
                        [Optional] Write program steps and errors to a log
                        file
  --extract-discordant  [Optional] Write discordant positions to a file called
                        [snp-panel]_discordant.txt
  -t THREADS, --threads THREADS
                        [Optional] Number of threads to use (default = 2)
```

## Special Options
### Filtering

Positions in the VCF file can be filtered by values in the FILTER and QUAL 
fields. To filter positions, use the `--filter-vcf` flag, in conjunction with 
`--qual` and/or `--filter` options. By filtering on the QUAL value, the program 
will include only variants that have quality scores greater than this value. By 
 filtering on the FILTER value, the program will include only variants that have
 this term in the concordance analysis. The filter value may be a single value 
 or a list of values separated by commas (but no spaces).
 

## Program Output

The Genome Concordance program generates two main output files: a metastatistics 
report containing the overall concordance statistics of the two files, and a 
statistics report containing per-sample concordance statistics. The `--output` 
option can be used to specify the prefix for "_metastatistics.txt" and 
"_statistics.txt" output files (the default prefix is "concordance").

##### Metastatistics
The following meta-statistics are reported:

* Total samples in the SNP panel file
* Number and percentage of SNP panel samples in the VCF file
* A list of samples in the SNP panel file and VCF file
* A list of samples in the SNP panel file but *not* the VCF file
* Number of probes in the SNP panel file and positions in the VCF file
* Number of positions shared between the SNP panel file and VCF file, based on 
genomic location
* The percentage of SNP panel positions and VCF positions that the previous 
value represents

##### Statistics

There are three output formats for the per-sample concordance statistics: basic,
 tabular (default), and pretty, which can be specified with `--output-type`. 
Basic and tabular output formats are similar (both are tab-delimited), but 
tabular output has more detailed explanation of the output statistics. The basic
 format is provided for users who wish to extract statistics values easily. The 
pretty format is not tab-delimited; rather, it creates a nicely formatted output
 table.

For each sample, the following statistics are reported in this order with 
percentages following the raw values in brackets:

* Number of markers shared between SNP panel and VCF file

Of the shared markers:

* Number of informational markers (percentage of shared markers)
* Number of non-informational markers (percentage of shared markers)

Of the markers with genotype information (informational):

* Number of homozygous reference concordant (percentage of informational)
* Number of homozygous alternate concordant (percentage of informational)
* Number of heterozygous concordant (percentage of informational)

**Concordancy analysis**

Total concordant and discordant markers:

* Number of total concordant markers (percentage of informational) ***
* Number of true concordant markers (percentage of informational) ***
* Number of discordant markers (percentage of informational)

Concordance breakdown:

* Number of homozygous reference concordant markers (percentage of concordant)
* Number of homozygous alternate concordant markers (percentage of concordant)
* Number of discordant markers where the SNP panel and VCF file are both 
homozygous: one is the reference allele, one is the alternate allele (percentage
 of discordant)
* Number of discordant markers where the SNP panel is homozygous and the VCF 
file is heterozygous: panel has the ref or alt allele, and the VCF file is 
ref/alt (percentage of discordant)
* Number of discordant makers where the SNP panel is homozygous and the VCF file
 contains alleles that are neither ref nor alt (percentage of discordant)

* Number of heterozygous concordant markers: the heterozygous portion of 
**total** concordant markers (percentage of concordant) ***
* Number of true heterozygous concordant markers: the heterozygous portion of 
**true** concordant markers (percentage of concordant) ***
* Number of heterozygous concordant markers where the genotype is reversed (i.e.
 alt/ref) (percentage of concordant)
* Number of discordant markers where the SNP panel is heterozygous and the VCF 
file is homozygous (either ref or alt) (percentage of discordant)
* Number of discordant markers where the SNP panel is heterozygous and the VCF 
file contains alleles that are neither ref nor alt (percentage of discordant)

---
##### A note on heterozygous concordance calculations

Sometimes heterozygous alleles appear "backwards" in the SNP panel compared to 
the VCF file, where the alternate allele is listed first. This program considers
 both ref/alt and alt/ref heterozygous alleles to be concordant, but the 
statistics distinguish between these cases. Heterozygous alleles where the SNP 
panel and VCF file alleles are both ref/alt are counted as True concordant, 
whereas Total concordant includes True concordant heterozygous alleles, all 
homozygous alleles, and alt/ref heterozygous alleles.

---

## Extracting discordant positions

Discordant positions can be extracted using the option `--extract-discordant`, 
which will write to a file prefixed with the SNP panel name, followed by 
"_discordant.txt". This file has the following columns:

| CHROM	| POS |	Name | Sample | VCF genotype | Panel genotype |
|-------|-----|------|--------|--------------|----------------|


1. Chromosome (CHROM) from VCF file
2. Position (POS) from VCF file
3. Marker name from SNP panel file
4. Name of the sample in which the position is discordant
5. Genotype in the VCF file
6. Genotype in the SNP panel




