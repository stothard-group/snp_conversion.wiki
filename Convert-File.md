# Converting a SNP panel file to a new format

The convert_file tool will convert multiple input files to the format specified by the user. An input directory may be specified (otherwise, this is the current working directory), and one or more files may be given. This tool will also run check_format on the initial file(s) and on the converted file(s) to ensure successful conversion. The program will not convert incorrectly formatted files.

```
usage: snp_conversion convert_file [-h] [--input-dir INPUT_DIR]
                                   [--file-list FILE_LIST]
                                   [--input-format {TOP,FWD,AB,LONG,DESIGN,PLUS,mixed,AFFY}]
                                   --output-format
                                   {TOP,FWD,AB,PLUS,DESIGN,LONG,AFFY-PLUS}
                                   [--output-name OUTPUT_NAME] [-t THREADS]
                                   [--conversion CONVERSION] --assembly
                                   ASSEMBLY --species SPECIES [-s] [--tabular]
                                   [-v] [--plink]
```
Required options: --output-format, --assembly, --species

## Input files

For information on input files, see the [Input Files](https://github.com/stothard-group/snp_conversion/wiki/Input-Files) page.

## Genotype Conversion Files

The convert_file tool requires genotype conversion file information to be specified with the `--conversion`, `--species`, and `--assembly` options. See [Genotype Conversion Files](https://github.com/stothard-group/snp_conversion/wiki/Genotype-Conversion-Files) for information.