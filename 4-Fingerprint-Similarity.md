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
#### Arguments
* -h, --help  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         show this help message and exit  
* -i , --input  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       specify path of input file [sdf, csv, xlsx]  
* -smi , --smiles  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    specify SMILES string on command line in double quotes  
* -sma , --smarts   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  specify SMARTS string on command line in double quotes  
* -d , --database  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    specify path of the database file [sdf or vsdb] or specify the shortcut for an integrated database  
* -o , --output  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      specify name of output file [default: fingerprint.sdf]  
* -m , --mode   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       choose a mode for similarity search [std, all_tauts, can_taut, no_std]  
* -np , --nproc  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      Specify the number of processors used when the application is run in multiprocessing mode  
* -f , --fingerprint&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   specify fingerprint to be used [rdkit, ecfp, fcfp, ap, tt, maccs], [default: fcfp]  
* -r , --radius   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     specify radius of circular fingerprints ecfp and fcfp [default: 3]  
* -nb , --nbits   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     specify bit size of fingerprints [default: 4096]  
* -s , --similarity  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  specify fingerprint similarity metric to be used [tan, dice, cos, sok, russ, kulc, mcco, tver], [default: tan]  
* -t , --top_hits  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    Maximum number of molecules with highest similarity to keep [default: 10]  
* -c , --cutoff   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     specify cutoff value for similarity coefficient  
* -nt , --ntauts   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    maximum number of query tautomers to be enumerated in mode all_tauts [default: 100]  
* -mf, --multfile  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    generate separate output files for every query molecule
* -p, --properties &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    if specified, calculated molecular properties are written to the output files  
* --filter    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         specify property to filter screening results  
* --mol_column   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      Specify name (or position) of mol column [SMILES/InChI] in csv/xlsx file if not automatically recognized  
* --delimiter   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       Specify delimiter of csv file if not automatically recognized  
* --header     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        Specify number of row in csv/xlsx file to be used as column names [default: 1, e.g. first row]  
* --pdf        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        generate a pdf file for all results  
* --simmap    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         generates similarity maps for supported fingerprints in pdf file  
* --no_chiral  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        specify if chirality should not be considered  
* --tver_alpha  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       specify alpha parameter (weighs database molecule) for Tversky similarity [default: 0.5]  
* --tver_beta   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;       specify beta parameter (weighs query molecule) for Tversky similarity [default: 0.5]  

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

Please make sure to always separate the shortcut and the value with an underscore, as shown in the examples in the table. Please note that the specified values are always considered as upper limit, e.g. nhac_5 means that only compounds with a maximum of 5 hydrogen acceptors are considered. In the following example, only those molecules with a Dice similarity higher than 0.5 and with a maximum cLogP of 2 are written to the output file, if any:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -s dice -c 0.5 --filter logp_2
```
It is also possible to specify multiple properties at the same time, e.g.:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -s dice -c 0.5 --filter logp_2 --filter mw_400
```
By default, the chirality of molecules is considered when generating fcfp, ecfp, atom pairs and topological fingerprints, e.g. two enantiomers  will have different fingerprints. This can be changed with the --no_chiral flag:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb --no_chiral
```
VSFlow offers the possibility to visualize the screening results as PDF file (--pdf flag) with 2D depictions of the molecules. In the following example, a PDF file containing the screening results along with some annotations, including the similarity value, the used fingerprint and the used similarity metric is generated in addition to the SD file:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -o frags_sim.sdf --pdf
```
If the --simmap flag is additionally specified, RDKit similarity maps are generated along with the 2D depiction of the molecule in the PDF file:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -o frags_sim.sdf --pdf --simmap
```
Note: similarity maps can not be generated for MACCS keys and when using the Tversky similarity metric. Instead, only a 2D depiction of the molecule is written to the PDF file.  

With the -p/--properties flag, all properties listed in the above table are additionally written to every results molecule in all output files:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -o frags_sim.sdf --pdf --simmap -p
```
When screening numerous query molecules in large compound databases, it might be useful to parallelize the similarity search on multiple threads with the -np/--nproc argument:
```bash
python vsflow.py fpsim -i examples/fragments.sdf -d Databases/pdb_std.vsdb -o frags_sim.sdf -np 12
```

### Usage of -m/--mode argument

The similarity search can be performed using different modes (std, all_tauts, can_taut, no_std) which can be specified with the -m/--mode argument. By default, the mode "std" is selected. To properly use the different modes, the database should be standardized with the "preparedb" functionality of VSFlow (see Page 'Prepare Databases'). Here is an overview what the respective modes does:

* std: standardizes (molvs standardization, removing of salt and neutralizing charges) query molecules, uses standardized database molecules for similarity search if database is standardized 
* all_tauts: standardizes query molecules and generates a maximum of n tautomers (default: n=100, can be changed with -nt/--ntauts argument) for all query molecules, performs similarity search with all query tautomers on standardized database molecules if database is standardized
* can_taut: standardizes query molecules and generates the canonical tautomer (according to molvs) for each query molecule, performs the similarity search with the canonical query tautomer on the canonical tautomer of the database molecules if database is standardized
* no_std: no standardization of query molecules

The different modes are useful to overcome issues arising from different molecule representations between query and database molecules. For example, the mode "can_taut" using the canonical tautomer may be useful to properly identify identical compounds despite being represented in different tautomeric states:

```bash
python vsflow.py fpsim -i fragments.csv -d Databases/pdb_ligs_std.vsdb -o frags_canon.sdf -m can_taut
```
When using the mode "all_taut", all possible tautomers (up to 100 by default, may be changed with -nt/--ntauts argument) of the query molecules are used for the similarity search. This may help to identify similar compounds particularly if the database is not standardized.