## Fingerprint Similarity Search

VSFlow includes a tool to search for similar compounds in large databases via fingerprint-based molecular similarity. It contains all fingerprints currently implemented in the RDKit (Morgan, RDKit, Topological Torsion and Atom Pairs fingerprint and MACCS keys) and different similarity measures (Tanimoto, Tversky, Cosine, Dice, Sokal, Russel, Kulczynski and McConnaughey similarity). It is possible to search for the n-nearest similar compounds as well as to provide a cutoff value for the similarity.

## General Usage

```bash
python vsflow.py fpsim {arguments}
```
To display the help with all available arguments:
```bash
python vsflow.py fpsim -h
```
### Arguments
* -h, --help  
show this help message and exit  

**Required:**
* -i, --input  
specify path of input file for query molecules  
**OR**
* -smi , --smiles  
specify SMILES string on command line in double quotes    

* -d , --database  
specify path/name of the database file [sdf, sdf.gz or vsdb] or specify the shortcut for an integrated database

**Optional:**
* -o , --output  
specify path/name of output file [default: fingerprint.sdf] 
* -m , --mode  
choose a mode for similarity search [std, all_tauts, can_taut, no_std]  
* -np , --nproc  
specify the number of processors to be used to run the application in multiprocessing mode  
* -f , --fingerprint  
specify fingerprint to be used [rdkit, ecfp, fcfp, ap, tt, maccs, from_db], [default: fcfp]  
* -r , --radius  
specify radius of circular fingerprints ecfp and fcfp [default: 2]  
* -nb , --nbits  
specify bit size of fingerprints [default: 2048]  
* -s , --similarity  
specify fingerprint similarity metric to be used [tan, dice, cos, sok, russ, kulc, mcco, tver], [default: tan]  
* -t , --top_hits  
specify maximum number of molecules with highest similarity to keep [default: 10]  
* -c , --cutoff  
specify cutoff value for similarity coefficient  
* -nt , --ntauts  
maximum number of query tautomers to be enumerated when mode (-m/--mode) all_tauts is used [default: 100]
* -mf, --multfile  
if specified, a separate output file for every query molecule is generated
* -p, --properties  
if specified, calculated molecular properties (e.g. MW, TPSA etc.) are written to the output files
* --filter  
specify molecular property to filter screening results, see documentation  
* --mol_column  
specify name (or position) of mol column [SMILES/InChI] in csv/xlsx file, if not automatically recognized  
* --delimiter  
specify delimiter of csv file if not automatically recognized  
* --pdf  
generate a pdf file in addition to the output file(s) with visualization of the 2D structures and annotation of similarity coefficient
* --simmap   
if specified, RDKit similarity maps for supported fingerprints are generated in the pdf file  
* --no_chiral  
if specified, chirality will not be considered for fingerprint generation  
* --tver_alpha  
specify alpha parameter (weighs database molecule) for Tversky similarity [default: 0.5]  
* --tver_beta  
specify beta parameter (weighs query molecule) for Tversky similarity [default: 0.5]  
 


## Detailed Usage

To perform a basic similarity search, simply specify an input file containing the query molecules (-i/--input) and a database file (-d/--database):
```bash
python vsflow.py fpsim -i {.sdf, .xlsx, .csv, .smi, .sma, .ich} -d {.sdf, .sdf.gz, .vsdb}
```
You can try it with some example files provided in the repository folder (see Pages "Prepare Databases" and "Substructure Search" for more details):
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/pdb_ligs.vsdb 
```
If no output file is specified, the results are written to an SD file named fingerprint.sdf. By default, a 2048 bit feature Morgan Fingerprint with radius 2 (FCFP4-like fingerprint) is used and the similarity is calculated with the Tanimoto metric. The 10 most similar compounds per query molecule are written to the output file by default. All of this may be changed with the appropriate arguments, e.g.:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/pdb_ligs.vsdb -f ecfp -r 3 -nb 4096 -s dice -t 20 -o sample_sim.xlsx
```
With the above statement, a non-feature Morgan Fingerprint (-f/--fingerprint) with 4096 bits (-nb/--nbits) and radius 3 (-r/--radius), a so called ECFP6-like fingerprint, is used. Similarities are calculated with the Dice metric (-s/--similarity) and the 20 most similar compounds (-t/--top_hits) are written to the output excel file named sample_sim.xlsx (-o/--output). In the following, the implemented fingerprints and similarity metrics and their shortcuts are listed:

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
python vsflow.py fpsim -i examples/sample.sdf -d examples/fda_std.vsdb -o sample_fda_sim.sdf -s dice -c 0.6
```
In the above case, only database molecules with a Dice similarity greater than 0.6 are written to the output file, if any (there should be no, set cutoff to 0.5 to get some results).  

When using the non-symmetrical Tversky similarity, the Tversky alpha parameter (--tver_alpha, weighs the query molecule, default is 0.5) and the Tversky beta parameter (--tver_beta, weighs the database molecule, default is 0.5) can additionally be adjusted:

```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/fda_std.vsdb -o sample_fda_tver.sdf -s tver --tver_alpha 0.7 --tver_beta 0.3
```

When providing numerous queries at the same time, it might be useful to generate separate output files for each query molecule with the -mf/--multfile flag:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/pdb_ligs.vsdb -o sample_sim_pdb.xlsx -mf
```
Instead of SD files, the query molecules may be also read from csv or excel files (containing the molecule as SMILES or InChI representations). VSFlow will try to recognize the separator (for csv files) as well as the column containing the SMILES/InChI automatically. However, if things go wrong, it is possible to specify all necessary parameters separately:
```bash
python vsflow.py fpsim -i examples/sample.csv -d examples/pdb_ligs.vsdb --delimiter ";" --mol_column smiles
```
SMILES (-smi/--smiles) can also be specified directly on the command-line, e.g.:
```bash
python vsflow.py fpsim -smi "NCCC1=C(CCC2CCCC2)C=CN=C1" -d examples/pdb_ligs.vsdb -o smiles_sim_pdb.xlsx
```
**Please make sure to put the SMILES in double quotes!**  

It is also possible to specify multiple SMILES at the same time, e.g:
```bash
python vsflow.py fpsim -smi "NCCC1=C(CCC2CCCC2)C=CN=C1" -smi "OC1=C(CC2CCCCC2)C=NC=C1" -d examples/fda.sdf -o fda_sim.sdf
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
python vsflow.py fpsim -i examples/sample.sdf -d examples/pdb_ligs.vsdb -s dice -c 0.5 --filter logp_2
```
You can quickly check if the filter worked by writing all calculated properties from the table to the output files (-p/--properties flag, see table above), in this case an excel file for convenience:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/pdb_ligs.vsdb -o sample_subs_filt.xlsx -s dice -c 0.5 -p --filter logp_2
```
It is also possible to specify multiple properties at the same time, e.g.:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/fda.sdf -o sample_subs_filt.xlsx --filter logp_2 --filter mw_400
```
By default, the chirality of molecules is considered when generating fcfp, ecfp, atom pairs and topological fingerprints, e.g. two enantiomers  will have different fingerprints. This can be changed with the --no_chiral flag:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/fda.sdf --no_chiral
```
VSFlow offers the possibility to visualize the screening results as PDF file (--pdf flag) with 2D depictions of the molecules. In the following example, a PDF file containing the screening results along with some annotations, including the similarity value, the used fingerprint and the used similarity metric is generated in addition to the SD file:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/fda.sdf -o sample_sim.sdf --pdf
```
If the --simmap flag is additionally specified, RDKit similarity maps are generated along with the 2D depiction of the molecule in the PDF file:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/fda.sdf -o sample_sim_maps.sdf --pdf --simmap
```
Note: similarity maps can not be generated for MACCS keys and when using the Tversky similarity metric. Instead, only a 2D depiction of the molecule is written to the PDF file.  

With the -p/--properties flag, all properties listed in the above table are additionally annotated for every results molecule in all output files:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/pdb_ligs.vsdb -o sample_sim_maps.sdf -p --pdf --simmap 
```
When screening numerous query molecules in large compound databases, it might be useful to parallelize the similarity search on multiple cores/threads with the -np/--nproc argument, e.g.:
```bash
python vsflow.py fpsim -i examples/sample.sdf -d examples/pdb_ligs.vsdb -np 12
```
Python's built-in multiprocessing module is used for parallelization.  

## Using pre-calculated fingerprints

For large, frequently used compound databases it might be useful to calculate the respective fingerprint for each compound only once and store it along with the molecule in the database. This will speed-up subsequent similarity searches since only the fingerprints for the query molecules have to be generated during the search. You can use the mode preparedb of VSFlow to pre-calculate fingerprints and store them within the virtual screening database (.vsdb) file (see Page "Prepare Databases" for more information). As an example, you can directly download (you need a working internet connection) all ligands from the PDB database and calculate the respective fingerprints as follows (see Page "Prepare Databases" for more information):
```bash
python vsflow.py preparedb -d pdb -o examples/pdb_fps -f ecfp -r 3 -nb 4096
```
The above command will download the PDB ligands, generate a 4096 bit ECFP-6-Morgan fingerprint for all ligands and store the fingerprint along with the molecule in a virtual screening database file named pdb_fps.vsdb in the examples folder.  

Of course you can also use a file as input, e.g. the FDA drugs in the examples folder:
```bash
python vsflow.py preparedb -i examples/fda.sdf -o examples/fda_fps -f ecfp -r 3 -nb 4096
```

Now, you can use the databases with pre-calculated fingerprints for the similarity search by passing "from_db" to the -f/--fingerprint argument, for example as follows:
```bash
python vsflow.py fpsim -i examples/sample.sdf -o sample_sim.xlsx -d examples/pdb_fps.vsdb -f from_db
```
VSFlow now reads the fingerprint parameters from the database file and calculates the fingerprints for the query molecules accordingly, then performs the similarity calculations.

## Usage of -m/--mode argument

The similarity search can be performed using different modes (std, all_tauts, can_taut, no_std) which can be specified with the -m/--mode argument. By default, the mode "std" is selected. To properly use the different modes, the database should be standardized with the "preparedb" functionality of VSFlow (see Page 'Prepare Databases'). Here is an overview what the respective modes does:

* std: standardizes query molecules (molvs standardization, removing of salt and neutralizing charges), uses standardized database molecules for similarity search if database is standardized 
* all_tauts: standardizes query molecules and generates a maximum of n tautomers (default: n=100, can be changed with -nt/--ntauts argument) for all query molecules, performs similarity search with all query tautomers on standardized database molecules if database is standardized
* can_taut: standardizes query molecules and generates the canonical tautomer (according to molvs) for each query molecule, performs the similarity search with the canonical query tautomer on the canonical tautomer of the database molecules if database is standardized
* no_std: no standardization of query molecules

The different modes are useful to overcome issues arising from different molecule representations between query and database molecules. For example, the mode "can_taut" using the canonical tautomer may be useful to properly identify identical compounds despite being represented in different tautomeric states:

```bash
python vsflow.py fpsim -i sample.sdf -d examples/pdb_ligs.vsdb -o sample_canon.sdf -m can_taut
```
When using the mode "all_tauts", all possible tautomers (up to 100 by default, may be changed with -nt/--ntauts argument) of the query molecules are used for the similarity search. This may help to identify similar compounds particularly if the database is not standardized.