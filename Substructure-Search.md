### Substructure Search

VSFlow can perform a substructure search in compound libraries (databases). The database file must be in format sdf, sdf.gz or vsdb. The query molecules/patterns must be in format sdf, xlsx or csv or can be specified as SMILES or SMARTS on the command-line. The implementation of the substructure search is based on the "GetSubstructMatches" functionality available for RDKit Mol objects.

### General Usage

```bash
python vsflow.py substructure {arguments}
```
To display the help with all available arguments:
```bash
python vsflow.py substructure -h
```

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