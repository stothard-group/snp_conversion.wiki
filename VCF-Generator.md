The vcf_generator tool accepts an Illumina genotype file in matrix format (AB, Forward, Top, Design, Plus), Illumina Long format, or Affymetrix format, and using previously computed variant position files for SNP datasets, converts the data to a VCF format file. Note that vcf_generator must be run on individual SNP panel files.

```
usage: snp_conversion vcf_generator [-h] --snp-panel SNP_PANEL
                                    [--panel-type {TOP,FWD,AB,DESIGN,LONG,PLUS,AFFY}]
                                    [-v] [--conversion CONVERSION] --assembly
                                    ASSEMBLY --species {bos_taurus,sus_scrofa}
                                    [--output OUTPUT] [-t THREADS] [-c]
                                    [--discard-snp]
```
Required options: `--snp-panel`, `--assembly`, `--species`

## Input Files

The vcf_generator tool first converts the input data to PLUS format (either Illumina 
or Affymetrix) prior to writing the VCF file. While the program will do this 
for you with any type of allowed input, **it is strongly recommended that you 
perform this conversion separately prior to running vcf_generator, by using the 
 convert_file utility within the snp_conversion program.** This is because 
 conversion can be a memory- and time-intensive process, and if the 
 vcf_generator program is stopped for any reason, conversion will need to be 
 redone. 
 
The SNP panel file may contain indels, and may contain positions for which 
there is no associated information in the genotype conversion key file. In 
both cases, the genotype in the VCF file will be listed as `./.`. 

## Genotype Conversion Files

The vcf_generator tool requires genotype conversion file information to be specified with the `--conversion`, `--species`, and `--assembly` options. See [Genotype Conversion Files](https://github.com/stothard-group/snp_conversion/wiki/Genotype-Conversion-Files) for information.

## Options

```
  --snp-panel SNP_PANEL
                        Name or path to the SNP panel file. Can be any
                        Illumina or Affymetrix format
  --panel-type {TOP,FWD,AB,DESIGN,LONG,PLUS,AFFY}
                        Type of panel file: 'TOP', 'FWD', 'AB', 'PLUS',
                        'DESIGN', 'LONG', 'AFFY'
  -v, --verbose-logging
                        [Optional] Write output to both STDOUT and log file
  --conversion CONVERSION
                        Directory containing genotype conversion key files
                        (default = variant_position_files)
  --assembly ASSEMBLY   Assembly name which must be included in genotype
                        conversion file name
  --species {bos_taurus,sus_scrofa}
                        Organism name
  --output OUTPUT       Full output file name to store VCF results (default:
                        [input basename].vcf
  -t THREADS, --threads THREADS
                        [Optional] Number of threads to use if conversion to
                        PLUS format is required (default = 2)
  -c, --compress        Compress VCF output file with gzip (not bgzip)
  --discard-snp         Set ID field values to '.' (default: ID field contains
                        SNP marker names)

```

## Program Output

The vcf_generator will create a VCF format file with the following metadata:
```
##fileformat=VCFv4.2
##filedate={1}
##source=vcf_generator.py
##reference={2}
##FORMAT=<ID=GT,Number=1,Type=String,Description="Genotype">
##vcf_generator_commandline.vcf_generator=<{3}>
```
1. Date (format: YearMonthDay)
2. Reference assembly name specified by `--assembly`
3. Parameters supplied to the vcf_generator by the user

### Main Data Fields

All missing data is indicated by `.`

CHROM and POS fields contain the chromosome and nucleotide position of the SNP, 
respectively. 

By default, the ID field contains the SNP panel marker names. To remove these 
values and replace them with a `.`, use the flag `--discard-snp`. 

REF and ALT fields contain the reference and alternative allele values defined 
in the genotype conversion key file. 

QUAL, FILTER, and INFO values are `.`

The FORMAT line is simply GT (genotype), and the genotype for each individual 
is listed in the subsequent columns. 

For more information on the VCF file format, see the 
[Samtools VCF specification document](https://github.com/samtools/hts-specs/blob/master/VCFv4.2.pdf).