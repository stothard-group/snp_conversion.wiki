# Checking the format of a SNP panel file

The check_format tool can be used to check the file format of multiple. An input directory may be specified (otherwise, this is the current working directory), and one or more files may be given.

```
usage: snp_conversion check_format [-h] [--input-dir INPUT_DIR]
                                   [--file-list FILE_LIST]
                                   [--input-format {TOP,FWD,AB,LONG,DESIGN,PLUS,AFFY,AFFY-PLUS,mixed}]
                                   [--get-snp-panel] [--conversion CONVERSION]
                                   --assembly ASSEMBLY --species SPECIES [-v]
                                   [-s] [--tabular] [--plink]

```
Required options: --assembly, --species

## Running check_format
There are two ways to run check_format:
1. Specifying an input format with the --input-format option. Use this option when:
 - all input file(s) are of the same format
 - a file is not correctly formatted, but you believe it to be in the specified format and wish to see a list of incorrect positions, given the specified format
2. Not specifying an input format by not including the --input-format option, OR specifying `--input-format mixed`. Use this option when:
 - you are not sure of the format of your file(s)
 - you are checking multiple files in different formats

## Special options

### Incorrect SNP threshold

By default, 95% of markers in these input files must be correct for the script to make a prediction. However, this value can be changed by editing the variable `minimum_correct_snp_fraction` at the top of `lib/check_format.py`.
