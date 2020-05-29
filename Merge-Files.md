# Merging multiple files of the same format

The merge_files tool will merge multiple SNP panel files. **Note that all input for the `merge_files` tool must be of the same file type. The merge_files tool does not check that this is the case, so the onus is on the user to use check_format, and ensure that only files of the same format are merged.**

```
usage: snp_conversion merge_files [-h] [--input-dir INPUT_DIR]
                                  [--file-list FILE_LIST]
                                  [--input-format {TOP,FWD,AB,LONG,DESIGN,PLUS,AFFY}]
                                  --output OUTPUT
```
Required options: `--output`

## Input Files

For information on input files, see the [Input Files](https://github.com/stothard-group/snp_conversion/wiki/Input-Files) page.

## Options
```
  --input-dir INPUT_DIR
                        Directory containing input file(s) (default directory:
                        current working directory)
  --file-list FILE_LIST
                        [Optional] Comma-separated list of files in the input
                        directory to be converted (no whitespace)
  --input-format {TOP,FWD,AB,LONG,DESIGN,PLUS,AFFY}
                        Type of file(s) expected: 'TOP', 'FWD', 'AB', 'LONG',
                        'DESIGN', 'PLUS', or 'AFFY'. 'mixed' may not be used
                        when merging files.
  --output OUTPUT       File name to write merged data
```

## Program Output

The `merge_files` tool creates an output file with the merged data. As 
stated above, it does not check the input file formats. It is strongly 
recommended that the user ensures that both files are of the same format prior 
to merging. SNPs that are found in both input files that are inconsistent 
within the same sample will cause the program to abort with the message

- "There are duplicate columns in the files which cannot be properly merged"
