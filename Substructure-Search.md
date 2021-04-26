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

In the following examples, all ligands found in the PDB database (with ideal geometries) were used as input file. You can download the original file here: http://ligand-expo.rcsb.org/dictionaries/Components-pub.sdf.gz. 

To perform a basic substructure search:
```bash
python vsflow.py substructure -i query.sdf -d  
```

