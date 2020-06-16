
Make sure that you have installed the required python libraries listed in the 
INSTALL file.

1. Download the program using git clone: 
`git clone https://github.com/stothard-group/snp_conversion.git`
2. Create a directory to store the conversion files. By default, the program 
looks for these in the directory `variant_position_files`, however this can be 
changed with the ``--conversion`` option.
3. Generate conversion files using the Nextflow workflow found in the 
Genotype Conversion File Builder repository at 
https://github.com/stothard-group/genotype_conversion_file_builder
4. Run the following check_format command:

```
./snp_conversion check_format --input-dir test/input_files/conversion \
--file-list 50kv3_mTOP_14June2019.txt \
--key-dir test/variant_position_files \
--assembly UMD3_1_chromosomes --species bos_taurus
```

This command will check the format of the file 50kv3_mTOP_14June2019.txt, and 
print the following results to the screen:
```
File 50kv3_mTOP_14June2019.txt is correctly formatted in Illumina TOP format
```

A more extensive test of all tools can be performed by following the 
[Installation instructions](https://github.com/stothard-group/snp_conversion/wiki/Installation).