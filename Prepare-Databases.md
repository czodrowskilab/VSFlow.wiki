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
Standardization includes: standardization according to molvs rules, disconnecting metals and salts, removing charges and generating the canonical tautomer. By default, a maximum of 100 tautomers are enumerated during the standardization process to prevent combinatorial explosion, this may be changed using the --max_tauts argument. Standardization is generally recommended and required to use some screening capabilities of VSFlow properly.  

By specifying the -c/--conformers flag, 3D conformers for all database compounds are additionally generated:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs_std_confs.vsdb -s -c
```
**Caveat: 3D information of molecules read from an input SD file are overwritten when generating conformers!**  
By default, 20 conformers per molecule are generated. This may be changed using the --nconfs argument. By specifying the --rms_thresh argument, only those conformers out of --nconfs which have an RMSD deviation (calculated on heavy atoms) greater than the specified value are retained, e.g.:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs_std_confs.vsdb -s -c --nconfs 100 --rms_thresh 0.3
```
With the above statement, all compounds are standardized, then 100 conformers per compound are generated and only those with an RMSD deviation greater than 0.3 are retained.  

Since standardization and especially conformer generation for large databases can be time-consuming, it is reasonable to parallelize tasks using the -np/--nproc argument. Here you can specify the number of cores/threads of your system to be used for parallelization. VSFlow takes care you don't use more threads than available. The following will distribute the above calculations on 24 threads using Python's built-in multiprocessing capabilities:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs_std_confs.vsdb -s -c --nconfs 100 --rms_thresh 0.3 -np 24
```
To further speed up calculations, the conformer generation itself can be further distributed to all available threads of the system via the C++ code of RDKit with the --boost flag:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs_std_confs.vsdb -s -c --nconfs 100 --rms_thresh 0.3 -np 24 --boost
```
This will distribute the calculations to 24 threads but will additionally use all other available threads to generate the conformers.  
**Caveat: Make sure you do not run other important stuff when parallelizing to all available threads since this may slow down your machine!**  

