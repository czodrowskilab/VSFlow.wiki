### Fingerprint Similarity Search

VSFlow includes a tool to search for similar compounds in large databases via fingerprint-based molecular similarity. It contains all fingerprints currently implemented in the RDKit (Morgan, RDKit, Topological Torsion, and Atom Pairs fingerprint and MACCS keys) and different similarity measures (Tanimoto, Tversky, Cosine, Dice, Sokal, Russel, Kulczynski and McConnaughey similarity). It is possible to search for the n-nearest similar compounds as well as to provide a cutoff value for the similarity.

### General Usage

```bash
python vsflow.py fpsim {arguments}
```
To display the help with all available arguments:
```bash
python vsflow.py fpsim -h
```
* -h, --help  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         show this help message and exit  
* -i , --input  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       specify path of input file [sdf, csv, xlsx]  
* -smi , --smiles  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    specify SMILES string on command line in double quotes  
* -sma , --smarts      specify SMARTS string on command line in double quotes  
* -d , --database      specify path of the database file [sdf or vsdb] or specify the shortcut for an integrated database  
* -o , --output        specify name of output file [default: fingerprint.sdf]  
* -m , --mode          choose a mode for similarity search [std, all_tauts, can_taut, no_std]  
* -np , --nproc        Specify the number of processors used when the application is run in multiprocessing mode  
* -f , --fingerprint   specify fingerprint to be used [rdkit, ecfp, fcfp, ap, tt, maccs], [default: fcfp]  
* -r , --radius        specify radius of circular fingerprints ecfp and fcfp [default: 3]  
* -nb , --nbits        specify bit size of fingerprints [default: 4096]  
* -s , --similarity    specify fingerprint similarity metric to be used [tan, dice, cos, sok, russ, kulc, mcco, tver], [default: tan]  
* -t , --top_hits      Maximum number of molecules with highest similarity to keep [default: 10]  
* -c , --cutoff        specify cutoff value for similarity coefficient  
* -nt , --ntauts       maximum number of query tautomers to be enumerated in mode all_tauts [default: 100]  
* -mf, --multfile      generate separate output files for every query molecule
* -p, --properties     if specified, calculated molecular properties are written to the output files  
* --filter             specify property to filter screening results  
* --mol_column         Specify name (or position) of mol column [SMILES/InChI] in csv/xlsx file if not automatically recognized  
* --delimiter          Specify delimiter of csv file if not automatically recognized  
* --header             Specify number of row in csv/xlsx file to be used as column names [default: 1, e.g. first row]  
* --pdf                generate a pdf file for all results  
* --simmap             generates similarity maps for supported fingerprints in pdf file  
* --no_chiral          specify if chirality should not be considered  
* --tver_alpha         specify alpha parameter (weighs database molecule) for Tversky similarity [default: 0.5]  
* --tver_beta          specify beta parameter (weighs query molecule) for Tversky similarity [default: 0.5]  

### Detailed Usage

To perform a basic similarity search, simply specify an input file containing the query molecules (-i/--input) and a database file (-d/--database):
```bash
python vsflow.py fpsim -i {sdf, xlsx, csv, smi, sma, ich} -d {sdf, sdf.gz, vsdb}
```
You can try it with some example files provided in the repository:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb 
```
If no output file is specified, the results are written to an SD file named fingerprint.sdf. By default, a 4096 bit feature Morgan Fingerprint with radius 3 (FCFP6-like fingerprint) is used and the similarity is calculated with the Tanimoto metric. The 10 most similar compounds per query molecule are written to the output file by default. All of this may be changed with the appropriate arguments, e.g.:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -f ecfp -r 2 -nb 2048 -s dice -t 20 -o frag_sim.xlsx
```
With the above statement, a non-feature Morgan Fingerprint (-f/--fingerprint) with 2048 bits (-nb/--nbits) and radius 2 (-r/--radius), a so called ECFP4-like fingerprint, is used. Similarities are calculated with the Dice metric (-s/--similarity) and the 20 most similar compounds (-t/--top_hits) are written to the output excel file named frag_sim.xlsx (-o/--output). In the following, the implemented fingerprints and similarity metrics and their shortcuts are listed:

#### Fingerprints

* fcfp: FCFP-like Morgan fingerprint from the RDKit (extended connectivity fingerprint with pharmacophore feature definitions, circular fingerprint)
* ecfp: ECFP-like Morgan fingerprint from the RDKit (extended connectivity fingerprint, circular fingerprint)
* rdkit: RDKit fingerprint (Daylight-like fingerprint, substructure fingerprint)
* ap: Atom Pairs fingerprint from the RDKit
* tt: Topological Torsion fingerprint from the RDKit
* maccs: SMARTS-based implementation of the 166 public MACCS key from the RDKit

#### Similarity Metrics

* tan: Tanimoto Similarity
* dice: Dice Similarity
* cos: Cosine Similarity
* sok: Sokal Similarity
* russ: Russel Similarity
* kulc: Kulczynski Similarity
* mcco: McConnaughey Similarity 
* tver: Tversky Similarity

It is also possible to provide a cutoff value (-c/--cutoff) for the respective similarity metric. The cutoff value must be between 0 and 1. Only compounds with a similarity higher than the cutoff value are now returned and written to the output file, e.g.:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -s dice -c 0.6
```
In the above case, only database molecules with a Dice similarity greater than 0.6 are returned, if any.  

When using the non-symmetrical Tversky similarity, the Tversky alpha parameter (--tver_alpha, weighs the query molecule, default is 0.5) and the Tversky beta parameter (--tver_beta, weighs the database molecule, default is 0.5) can additionally be adjusted:

```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -s tver --tver_alpha 0.7 --tver_beta 0.3
```

When providing numerous queries at the same time, it might be useful to generate separate output files for each query molecule with the -mf/--multfile flag:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -t 20 -mf
```
Instead of SD files, the query molecules may be also read from csv or excel files (containing the molecule as SMILES or InCHI representations). VSFlow will try to recognize the separator (for csv files) as well as the header and the column containing the molecule automatically. However, if things go wrong, it is possible to specify all necessary parameters separately:
```bash
python vsflow.py fpsim -i examples/fragments.csv -d Databases/pdb_std.vsdb --delimiter "," --header 1 --mol_column smiles
```
SMILES (-smi/--smiles) or SMARTS (-sma/--smarts) can also be specified directly on the command-line, e.g.:
```bash
python vsflow.py fpsim -smi "C1=CN=CC=C1" -d Databases/pdb_std.vsdb
```
**Please make sure to put the SMILES and SMARTS in double quotes!**  
It is also possible to specify multiple patterns at the same time, e.g:
```bash
python vsflow.py fpsim -smi "C1=CN=CC=C1" -smi "FC1=CC=CC=C1" -d Databases/pdb_std.vsdb
```
VSFlow also offers the possibility to directly filter the screening results by some common physicochemical properties using the --filter argument. The following table summarizes the supported properties and their shortcuts together with some examples:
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

Please make sure to always separate the shortcut and the value with an underscore, as shown in the examples in the table. The value is understood as the uppeWith the following example, only those molecules with a Dice similarity higher than 0.5 and and 
 