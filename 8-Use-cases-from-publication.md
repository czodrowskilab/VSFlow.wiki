# Use cases from publication
All files can be found in the `examples` folder in this GitHub repository. For further explanation, please read the paper (in progress).
* database `fda.sdf`: FDA-approved drugs from the ZINC database, >1600 mols
* sd file `2gqg_C_1N1.sdf`: from PDB


## Substructure Search

`vsflow substructure -sma "s:1:c:n:c:c:1" -d fda.sdf -o substructure.sdf --pdf`

Searches for a thiazole substructure of the drugs. Generates sdf (substructure.sdf) as well as pdf (substructure.pdf) output file. For more information, see Chapter 3.

## Fingerprint Similarity

`vsflow fpsim -d fda.sdf -o fingerprint.xlsx --pdf --simmap -smi "Cc1cccc(c1NC(=O)c2cnc(s2)Nc3cc(nc(n3)C)N4CCN(CC4)CCO)Cl"` 

Default parameters (see Chapter 4). Creates excel (fingerprint.xlsx) and pdf output files (fingerprint.pdf).

## Shape Similarity

### Prepare database 

`vsflow preparedb -i fda.sdf -np 8 -c -o fda_multiple_confs.vsdb`

Multiple conformers needed for shape screening. Chapter 2 provides more information on how to prepare databases.

### Run shape screen

`vsflow shape -i 2gqg_C_1N1.sdf -np 8 -d database_zinc_fda_multiple_confs.vsdb -o shape.sdf --pymol`

Default parameters (see Chapter 5 for more details); creates two sd files and a pymol session file: query molecule (shape\_1\_query.sdf), found hits (shape\_1.sdf), hits and query molecule (shape\_1.pse).
