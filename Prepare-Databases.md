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
  -h, --help  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;          show this help message and exit  
  -i, --input &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;specify path of input file [sdf, csv, xlsx] (required)  
  -o , --output &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        specify name of output file [default: prep_database.vsdb]  
  -int , --integrate &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   specify shortcut for database; saves database to $HOME/VSFlow_Databases  
  -intg, --int_global &nbsp;&nbsp;&nbsp;  stores database in {path_to_script}/Databases instead of $HOME/VSFlow_Databases, can only be specified together with --integrate flag  
  -s, --standardize&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     standardizes molecules, removes salts and associated charges  
  -c, --conformers &nbsp;&nbsp;&nbsp;&nbsp;     generates multiple 3D conformers, required for mode shape  
  -np , --nproc  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      specify number of processors to run application in multiprocessing mode  
  --max_tauts   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         maximum number of tautomers to be enumerated during standardization process  
  --nconfs   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;           maximal number of conformers generated  
  --rms_thresh &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         if specified, only those conformations out of nconfs that are at least this different are retained (RMSD calculated on heavy atoms)  
  --seed  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;              specify seed for random number generator, for reproducibility  
  --boost &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;              distributes conformer generation on all available threads of your cpu  

|                     |             | 
|---------------------|-------------|
|-h, --help           | show this help message and exit | 
| -i, --input         | specify path of input file [sdf, csv, xlsx] (required)|
| -o , --output       | specify name of output file [default: prep_database.vsdb]|
| -int , --integrate  |specify shortcut for database; saves database to $HOME/VSFlow_Databases|  
| -intg, --int_global |stores database in {path_to_script}/Databases instead of $HOME/VSFlow_Databases, can only be specified together with --integrate flag |
| -s, --standardize   |    standardizes molecules, removes salts and associated charges  |
| -c, --conformers    |generates multiple 3D conformers, required for mode shape |
| -np , --nproc       | specify number of processors to run application in multiprocessing mode | 
|--max_tauts          |      maximum number of tautomers to be enumerated during standardization process  |
| --nconfs            |        maximal number of conformers generated  |
| --rms_thresh        | if specified, only those conformations out of nconfs that are at least this different are retained (RMSD calculated on heavy atoms)  |
|--seed               |            specify seed for random number generator, for reproducibility  |
| --boost             |            distributes conformer generation on all available threads of your cpu |


|  Sequence   | Result                                                        |
|-------------|---------------------------------------------------------------|
| `a?c`       | Matches `abc`, `axc`, and `aac`. Does not match `ac`, `abbc`, | 
|             | or `a/c`.                                                     |
|-------------|---------------------------------------------------------------|
| `a*c`       | Matches "ac", "abc" and "azzzzzzzc". Does not match "a/c".    |
|-------------|---------------------------------------------------------------|
| `foo...bar` | Matches "foobar", "fooxbar", and "fooz/blaz/rebar". Does not  |
|             | match "fo/obar", "fobar" or "food/bark".                      |
|-------------|---------------------------------------------------------------|
| `....obj`   | Matches all files anywhere in the current hierarchy that end  |
|             | in ".obj". Note that the first three periods are interpreted  |
|             | as "...", and the fourth one is interpreted as a literal "."  |
|             | character.                                                    |
|-------------|---------------------------------------------------------------|

### Detailed Usage

In the following examples, all ligands found in the PDB database (with ideal geometries) were used as input file. You can download the original file here: http://ligand-expo.rcsb.org/dictionaries/Components-pub.sdf.gz.  

With the following command, the input file is simply converted to a vsdb file, without performing any standardization or conformer generation:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs.vsdb 
```
It is generally recommended to convert frequently used compound libraries to vsdb files because loading speed is typically much faster compared to SD files. If you do not provide an output file name, the output is written to prep_database.vsdb by default. It is not necessary to provide the file extension for the output file. However, it is essential to provide the file extension for the input file since VSFlow recognizes the file format from its file extension.  

By specifying the -s/--standardize flag, all compounds in the database are additionally standardized:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs_std.vsdb -s
```
Standardization includes: standardization according to molvs rules, disconnecting metals and salts, removing charges and generating the canonical tautomer. By default, a maximum of 100 tautomers are enumerated during the standardization process to prevent combinatorial explosion, this may be changed using the --max_tauts argument. Standardization is generally recommended and required to use some screening capabilities of VSFlow properly.  

By specifying the -c/--conformers flag, 3D conformers for all database compounds are additionally generated:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs_std_confs.vsdb -s -c
```
You can optionally use the --seed argument to specify a seed for the random number generator for reproducibility purposes:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -o pdf_ligs_std_confs.vsdb -s -c --seed 42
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

### Integration of Databases

Instead of specifying the -o/--output argument, it is also possible to "integrate" the database into VSFlow using the -int/--integrate and -intg/--int_global arguments. Do not provide a file extension in this case, just use a shortcut instead:
```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -int pdb -s -c
```
With the above command, the prepared database is saved as file pdb.vsdb to the folder "VSFlow_Databases" in the user's HOME directory. VSFlow  can now access the database from throughout the system, the user only needs to pass the shortcut name to the -d/--database argument, e.g. for a substructure search (see page Substructure Search for more information):
```bash
python vsflow.py substructure -smi C1=CN=CC=C1 -d pdb -o pyr_sub.sdf
```
When the -intg/--int_globally argument is specified together with the -int/--integrate argument, the prepared database is saved to the folder "Databases" in the VSFlow repository folder instead of being saved in the user's HOME directory:

```bash
python vsflow.py preparedb -i Components-pub.sdf.gz -int pdb -intg -s -c
```
This may be useful if VSFlow is run on a server with multiple users and some databases should be accessible for all users. In this case, it is reasonable to save the database to the repository folder.
