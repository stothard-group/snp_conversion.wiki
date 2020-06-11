# Genotype Conversion Files (Variant files)


Variant files contain conversion information for the markers in each SNP panel, 
which is specific to the genomic assembly. Variant files should be placed in 
the directory `variant_position_files/[species]/[assembly]/`. A different 
variant file directory can be specified, but it must preserve the 
`[dir]/[species]/[assembly]/` structure. Please store the variant files, 
and only the variant files, in their own directory. These files can be generated 
using the Nextflow workflow found in the Genotype Conversion File Builder 
repository at 
https://github.com/stothard-group/genotype_conversion_file_builder

**To get a list of available species and assembly names:**

`./snp_conversion conversion_list [--conversion]`

The `--conversion` value is optional (default: variant_position_files)
 
## Sample Output

An example output of the above command is shown:
```
Available species and assembly names:
 - bos_taurus
    - ARS-UCD1_2_Btau5_0_1Y
    - UMD3_1_chromosomes
 - sus_scrofa
    - USMARCv1_0
    - sscrofa10_2
    - sscrofa11_1
```

## Specifying species and assembly in snp_conversion tools

 The assembly name and species must therefore be specified when running 
`check_format`, `convert_file`, `genotype_concordance`, and `vcf_generator` 
using the `--assembly` and 
`--species` options, respectively. The filename for all variant files will have 
the structure 

`[panel name].[assembly].[conversion|position].csv[.gz]`.

SNP conversion tools will detect the matching or best-matching variant file(s). 
Ideally, the user input file will contain all the markers present in a single 
variant file, and this file will be selected for conversion. If there is not an 
exact match between the user input markers and those in the variant file, SNP 
conversion utilities will select the file that contains all matching markers, 
with the fewest additional ones. If there are markers in the user input file 
that are not found in the best-matching variant file, snp_conversion will 
select the smallest variant file(s) that contain all or most of these markers, 
until all variants in the input file are found. If one or more markers in the 
input file are not found in any variant file, snp_conversion 
will exit and print the orphan markers to the file 
`[snp panel basename]_problem_variants.txt`.

Variant files occasionally contain conflicting SNP information for the same 
marker. If the input dataset contains data from multiple panels, and if a marker 
in the input dataset has conflicting information *in the selected panels*, 
snp_conversion will exit and list the affected marker(s).

The option `--get-snp-panel` will return the name of the panel(s) selected by the 
program.

Variant files must be in csv format, however they may be compressed using zip, 
gzip, or bzip2. Note that *tar.gz and *tar files are not permitted.  

The variant file headers (indicated by lines beginning with '#') contain more 
information about variant file structure. 

---
**NOTE**

There may be cases where the user wishes to exclude one or more variant files from 
consideration. Simply remove or move these files outside of the 
`variant_position_files/[species]/[assembly]/` structure.

---