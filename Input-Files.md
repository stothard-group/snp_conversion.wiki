In general, this program accepts files of Illumina matrix, Illumina Long, and Affymetrix formats. See files in [test/input_data/](https://github.com/stothard-group/snp_conversion/tree/master/test/input_files) for examples of each format and the subsection [Input File Types](#input-file-types) for more information.

## Internal File Formatting

### Illumina matrix and long formats

SNP conversion modules expect matrix and long files to have a header block and 
a data block:

[Header]

... header information ...

[Data]

... data ...

The following input format structures are accepted (with warnings):

- Files lacking the [Header] block (they begin with [Data])
- Files with an empty [Header] block ([Header]\n[Data])
- Files beginning with sample names in the case of matrix files, or 
Sample ID-Allele1-Allele2 etc. in the case of long format files 

### Affymetrix format

SNP conversion modules expect Affymetrix files to begin with the data, where 
the first line should contain sample names under the column name 'probeset_id', 
followed by two identical column names for each sample. If an Affymetrix file 
contains a header, remove the header information before submitting as an input 
file.

## Input file types

See [DNA strand designations](https://github.com/stothard-group/snp_conversion/blob/master/docs/dna_strand_designations.pdf) for an in-depth 
explanation of the Illumina Forward, Top, AB, and Design formats as they relate 
to the genome.

Briefly:
 - Design strand: the strand used by Illumina to design probes
 - Forward strand: Forward strand as designated by dbSNP (depends on NCBI genome
  build)
 - Plus strand: the 5' end of the plus strand is at the tip of the short (p) 
 arm of the chromosome. This designation 
 also relies on genome build and is used by HapMap and 1000 Genomes Project
 - Top: nomenclature developed by Illumina using sequence-based context to 
 assign strand designations that does not change regardless of database or 
genome assembly used

The native Affymetrix format is the same as the Illumina Top format. SNP 
Conversion allows it to be converted to PLUS format and vice versa (but not to 
any other format).

**Important notes**:
 - Plus and Forward format are not necessarily the same
 - The AB format does not discriminate between SNPs and indels 

