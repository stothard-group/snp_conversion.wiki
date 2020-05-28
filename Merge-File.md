# Merging multiple files of the same format

The merge_files tool will merge multiple SNP panel files. **Note that all input for the `merge_files` tool must be of the same file type. The merge_files tool does not check that this is the case, so the onus is on the user to use check_format, and ensure that only files of the same format are merged.**

```
usage: snp_conversion merge_files [-h] [--input-dir INPUT_DIR]
                                  [--file-list FILE_LIST]
                                  [--input-format {TOP,FWD,AB,LONG,DESIGN,PLUS,mixed,AFFY}]
                                  --output OUTPUT
```
Required options: `--output`

## Input Files

For information on input files, see the [Input Files](https://github.com/stothard-group/snp_conversion/wiki/Input-Files) page.

## Program Output

The `merge_files` tool creates an output file with the merged data. As 
stated above, it does not check the input file formats. It is strongly 
recommended that the user ensures that both files are of the same format prior 
to merging. SNPs that are found in both input files that are inconsistent 
within the same sample will cause the program to abort with the message

- "There are duplicate columns in the files which cannot be properly merged"
