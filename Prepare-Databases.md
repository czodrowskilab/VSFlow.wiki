### Databases

VSFlow contains a tool to prepare compound libraries for virtual screening. It allows for standardization of the molecules as well as generation of multiple conformers. As input files, sdf/sdf.gz, csv and excel (containing molecules as SMILES or InChI) are supported. The output file is a "virtual screening database file" with the file extension .vsdb. The vsdb file is a pickle file containing all molecules in a special dictionary format ready to use with VSFlow.  

### General Usage
```bash
python vsflow.py preparedb {arguments}
```
The following command will display the help with all available arguments:
```bash
python vsflow.py preparedb -h
```
|        |         |  |
| ------------- |:-------------:| -----:|
 | -h| --help   |               show this help message and exit  |
  |-i  |--input  | specify path of input file [sdf, sdf.gz, csv, xlsx] (required) |  

### Detailed Usage

In the following examples, all ligands found in the PDB database (with ideal geometries) were used. You can download the original file here: http://ligand-expo.rcsb.org/dictionaries/Components-pub.sdf.gz.  

With the following command, the input file is simply converted to a vsdb file, without performing any standardization or conformer generation:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs.vsdb 
```
It is generally recommended to convert frequently used compound libraries to vsdb files because loading speed is typically much faster compared to SD files.  

By specifying the -s/--standardize flag, all compounds in the database are additionally standardized:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs_std.vsdb -s
```
Standardization includes: standardization according to molvs rules, disconnecting metals and salts, removing charges and generating the canonical tautomer. Standardization is generally recommended and required to use some screening capabilities of VSFlow properly.  



