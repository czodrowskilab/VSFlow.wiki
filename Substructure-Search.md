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
It is also possible to specify the query directly as SMILES or SMARTS on the command-line:
```bash
python vsflow.py substructure -smi "FC1=CC=CC=C1" -d Databases/pdb_ligs_std.vsdb
```
```bash
python vsflow.py substructure -sma "[C,N]1CCCCC1" -d Databases/pdb_ligs_std.vsdb
```
**Please make sure to put the SMILES or SMARTS in double quotes.**  

