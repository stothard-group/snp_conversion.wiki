## System Requirements

snp_conversion was developed and tested with Python version 3.6.3. It is not compatible with Python2. Python 3 must be
installed to use this program.

## Installation Instructions

**NOTE:** Use of snp_conversion is supported on Unix-based operating systems (Mac OSX,
Linux) and on Windows Subsystem for Linux (WSL). Use within Windows itself is
not supported.

There are no special installation instructions for snp_conversion. All required dependencies can be installed using the [pip
package installer for python](https://pypi.org/project/pip/).

Download the program from GitHub or clone it into your directory. To download
all dependencies, install the snp_convserion wheel with

`pip3 install dist/snp_conversion_ekherman-2.0-py3-none-any.whl`

Use the `--user` flag for a local install.


If you already have all the required dependencies listed below, you can simply
run snp_conversion with:

`./snp_conversion`

If you would like to test the snp_conversion program with an array of sample commands, cd into the `test/` directory and execute:
```
chmod u+x test_script.sh
./test_script.sh
```

This will run 12 test commands and output files to the directory `test/test_output/`. It will then compare the results with pre-computed files in `test/sample_output/`. If the test is successful, all output files will be compared with the result

`No differences found`. 

For more information on the sample commands, see [Sample Commands](https://github.com/stothard-group/snp_conversion/wiki/Sample-Commands)

## Required Dependencies

snp_conversion requires the following non-standard
libraries:

 - pandas
 - numpy
 - toolz
 - scikit-allel
 - dask (scikit-allel dependency)

Non-standard libraries can be installed with pip3:

`pip3 install [library]`

Or conda:

`conda install -c conda-forge [library]`


The following standard libraries are required by both programs:

 - os
 - atexit
 - warnings
 - argparse
 - sys
 - time
 - functools
 - platform
 - concurrent.futures
 - zipfile
 - gzip
 - bz2
 - io
 - collections
