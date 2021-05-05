### Substructure Search

VSFlow can perform a substructure search in compound libraries (databases). The database file have the format .sdf, .sdf.gz or vsdb (see Page "Prepare Databases" how to generate a .vsdb file). The query molecules/patterns can be provided in multiple formats (.sdf, .xlsx, .csv , .tsv, .smi, .sma, .ich) or can be directly specified as SMILES or SMARTS on the command-line. The implementation of the substructure search is based on the "GetSubstructMatches" functionality available for RDKit Mol objects.

### General Usage

```bash
python vsflow.py substructure {arguments}
```
To display the help with all available arguments:
```bash
python vsflow.py substructure -h
```
#### Arguments
* -h, --help   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     show this help message and exit
* -i , --input   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   specify path of input file [sdf, csv, xlsx]
* -smi , --smiles  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; specify SMILES string on command line in double quotes
* -sma , --smarts&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   specify SMARTS string on command line in double quotes
* -d , --database &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  specify path of the database file [sdf or vsdb] or specify the shortcut for an integrated database
* -o , --output  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   specify name of output file [default: substructure.sdf]
* -m , --mode   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    choose a mode for substructure search [std, all_tauts, can_taut, no_std]
* -np , --nproc  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   Specify the number of processors used when the application is run in multiprocessing mode.
* -fm, --fullmatch&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  when specified, only full matches are returned
* -p, --properties&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  if specified, calculated molecular properties are written to the output files
* -nt , --ntauts&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    maximum number of query tautomers to be enumerated in mode all_tauts [default: 100]
* -mf, --multfile&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   generate separate output files for every query molecule
* --filter    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      specify property to filter screening results
* --mol_column&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      Specify name (or position) of mol column [SMILES/InChI] in csv/xlsx file if not automatically recognized
* --delimiter  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     Specify delimiter of csv file if not automatically recognized
* --header   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       Specify number of row in csv/xlsx file to be used as column names [default: 1, e.g. first row]
* --pdf   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;          generate a pdf file for all results
* --combine  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       if specified, multiple arguments provided via -smi or -sma are combined to one query

### Detailed Usage

In the following examples, the database file prepared in the Section 'Prepare Databases' (pdf_ligs_std.vsdb) which can be found in the Databases folder and the original SD file which can be downloaded from the pdb web page (http://ligand-expo.rcsb.org/dictionaries/Components-pub.sdf.gz) are used. The sample query file can be found in the folder examples.

To perform a basic substructure search specify and input file containing the query molecules and a database file:
```bash
python vsflow.py substructure -i {sdf, xlsx, csv, smi, sma, ich} -d {sdf, sdf.gz, vsdb}
```
If no name for the output file is specified, the output is written to an SD file named substructure.sdf.
You can try it with sample files provided in the repository folder:
```bash
python vsflow.py substructure -i examples/fragments.sdf -d Databases/pdb_ligs_std.vsdb
```
In addition to an SD file, the substructure results can also be written to a csv or xlsx file. Just specify the respective file extension, e.g.:
```bash
python vsflow.py substructure -i examples/fragments.sdf -d Databases/pdb_ligs_std.vsdb -o fragment_subs_pdb.xlsx
```
It is also possible to specify the query directly as SMILES (-smi/--smiles) or SMARTS (-sma/--smarts) on the command-line:
```bash
python vsflow.py substructure -smi "FC1=CC=CC=C1" -d Databases/pdb_ligs_std.vsdb -o fragment_subs_pdb.csv
```
```bash
python vsflow.py substructure -sma "[C,N]1CCCCC1" -d Databases/pdb_ligs_std.vsdb -o fragment_subs_pdb.sdf
```
**Please make sure to put the SMILES or SMARTS in double quotes.**  

It is also possible to specify multiple SMILES or SMARTS at the same time, e.g.:
```bash
python vsflow.py substructure -smi "FC1=CC=CC=C1" -smi "C1=CN=CC=C1" -d Databases/pdb_ligs_std.vsdb -o fragment_subs_pdb.csv
```
With the above command, the two smiles are treated as separate queries. By specifying the --combine flag, the two smiles are treated as one query. Only molecules in the database containing both patterns as substructure are written to the output file:
```bash
python vsflow.py substructure -smi "FC1=CC=CC=C1" -smi "C1=CN=CC=C1" -d Databases/pdb_ligs_std.vsdb -o fragment_subs_pdb.csv --combine
```
If the query molecules are provided as xlsx or csv file, VSFlow tries to automatically detect the molecule column (containing SMILES or InChI) as well as the separator and the header row. In case it does not work at some point, an error message is displayed. It is now possible to manually specify the necessary parameters:
```bash
python vsflow.py substructure -i fragments.csv -d Databases/pdb_ligs_std.vsdb --header 2 --mol_column smiles --delimiter ","
```
When providing multiple query molecules at the same time, it may be useful to generate a dedicated output file for every query molecule with the -mf/--multfile flag:
```bash
python vsflow.py substructure -i examples/fragments.sdf -d Databases/pdb_ligs_std.vsdb -o fragment_subs_pdb.xlsx -mf
```
In the above case, three excel files (1-3) containing the results for the respective query are generated.  

VSFlow also offers the possibility to directly filter the results by some physicochemical properties with the --filter argument, e.g.:
```bash
python vsflow.py substructure -i fragments.csv -d Databases/pdb_ligs_std.vsdb -o fragments_filt.sdf --filter mw_300
```
With the above command, only those substructure results with a maximum molecular weight of 300 Da are written to the output file. In the following table, the supported properties and their shortcuts are summarized:

##### Property table
| property        | shortcut           | example  |
| :------------- |-------------| -----|
| Molecular Weight in Da     | mw | mw_300 |
| cLogP value     | logp     |   logp_1.5 |
| number of H donors|    nhdo   |    nhdo_3 |
| number of H acceptors |  nhac     |   nhac_5 |
| number of rotatable bonds| nrob    |    nrob_5 |
| number of aromatic rings | naro      |    naro_3|
| number of heteroaromatic rings | nhet    |    nhet_3 |
| topological polar surface area in A<sup>2</sup>| tpsa |    tpsa_80 |

Make sure to separate the shortcut for the property and the value with an underscore (see examples in the table). Please note that the specified values are always considered as upper limit, e.g. nhac_5 means that only compounds with a maximum of 5 hydrogen acceptors are considered. It is also possible to combine several properties, e.g.:
```bash
python vsflow.py substructure -i fragments.csv -d Databases/pdb_ligs_std.vsdb -o fragments_filt.sdf --filter mw_400 --filter logp_3
```
With the above statement, only those database compounds containing the respective substructure and possessing a maximum molecular weight of 400 Da and a maximum clogP of 3 are written to the output file.  

It is also possible to return only full matches, e.g. only compounds fully similar to the queries (in fact it is no longer a substructure search then, but perhaps useful sometimes), by specifying the -fm/--fullmatch flag:
```bash
python vsflow.py substructure -i fragments.csv -d Databases/pdb_ligs_std.vsdb -o fragments_filt.sdf -fm
```
In addition to the sdf/xlsx/csv output files, VSFlow can also generate a PDF file for the substructure results with 2D depiction of the molecule structure, highlighting of the substructure and annotation of molecular properties. Simply specify the --pdf flag:
```bash
python vsflow.py substructure -i fragments.csv -d Databases/pdb_ligs_std.vsdb -o fragments_filt.sdf --pdf
```
If the -p/--properties is specified, all properties listed in the above table are additionally written to all output files:
```bash
python vsflow.py substructure -i fragments.csv -d Databases/pdb_ligs_std.vsdb -o fragments_filt.sdf --pdf -p
```
For larger databases and numerous queries, it might be useful to parallelize the substructure search with the -np/--nproc argument on multiple threads. VSFlow makes sure you do not use more threads than available:
```bash
python vsflow.py substructure -i fragments.csv -d Databases/pdb_ligs_std.vsdb -o fragments_filt.sdf -np 12
```
The above command performs the substructure search using 12 threads of your system. Parallelization is done with Python's built-in multiprocessing capabilities.

### Usage of -m/--mode argument

The substructure search can be performed using different modes (std, all_tauts, can_taut, no_std) which can be specified with the -m/--mode argument. By default, the mode "std" is selected. To properly use the different modes, the database should be standardized with the "preparedb" functionality of VSFlow (see Page 'Prepare Databases'). Here is an overview what the respective modes does:

* std: standardizes (molvs standardization, removing of salt and neutralizing charges) query molecules, uses standardized database molecules for substructure search if database is standardized 
* all_tauts: standardizes query molecules and generates a maximum of n tautomers (default: n=100, can be changed with -nt/--ntauts argument) for all query molecules, performs substructure search with all query tautomers on standardized database molecules if database is standardized
* can_taut: standardizes query molecules and generates the canonical tautomer (according to molvs) for each query molecule, performs the substructure search with the canonical query tautomer on the canonical tautomer of the database molecules if database is standardized
* no_std: no standardization of query molecules

The different modes are useful to overcome issues arising from different molecule representations between query and database molecules. For example, the mode "can_taut" using the canonical tautomer may be useful to properly identify identical compounds despite being represented in different tautomeric states. To do so, run the substructure search in mode "can_taut" and return only full matches (see also above):

```bash
python vsflow.py substructure -i fragments.csv -d Databases/pdb_ligs_std.vsdb -o fragments_filt.sdf -fm -m can_taut
```
When using the mode "all_taut", all possible tautomers (up to 100 by default, may be changed with -nt/--ntauts argument) of the query molecules are used for the substructure search. This may help to identify matching compounds particularly if the database is not standardized.




