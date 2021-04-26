### Substructure Search

VSFlow can perform a substructure search in compound libraries (databases). The database file must be in format sdf, sdf.gz, xlsx or csv (containing the molecule as SMILES or InChI) or vsdb. The query molecules/patterns must be in format sdf, xlsx or csv or can be specified as SMILES or SMARTS on the command-line. The implementation of the substructure search is based on the "GetSubstructMatches" functionality available for RDKit Mol objects.

### General Usage

```bash
python vsflow.py substructure {arguments}
```
To display the help with all available arguments:
```bash
python vsflow.py substructure -h
```

### Detailed Usage

In the following examples, the database file prepared in the Section 'Prepare Databases' (pdf_ligs_std.vsdb) which can be found in the Databases folder and the original SD file which can be downloaded from the pdb web page (

To perform a basic substructure search:
```bash
python vsflow.py substructure -i query.sdf -d  
```

