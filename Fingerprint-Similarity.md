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
* -h, --help           show this help message and exit  
  -i , --input         specify path of input file [sdf, csv, xlsx]  
  -smi , --smiles      specify SMILES string on command line in double quotes  
  -sma , --smarts      specify SMARTS string on command line in double quotes  
  -d , --database      specify path of the database file [sdf or vsdb] or specify the shortcut for an integrated database  
  -o , --output        specify name of output file [default: fingerprint.sdf]  
  -m , --mode          choose a mode for similarity search [std, all_tauts, can_taut, no_std]  
  -np , --nproc        Specify the number of processors used when the application is run in multiprocessing mode  
  -f , --fingerprint   specify fingerprint to be used [rdkit, ecfp, fcfp, ap, tt, maccs], [default: fcfp]  
  -r , --radius        specify radius of circular fingerprints ecfp and fcfp [default: 3]  
  -nb , --nbits        specify bit size of fingerprints [default: 4096]  
  -s , --similarity    specify fingerprint similarity metric to be used [tan, dice, cos, sok, russ, kulc, mcco, tver], [default: tan]  
  -t , --top_hits      Maximum number of molecules with highest similarity to keep [default: 10]  
  -c , --cutoff        specify cutoff value for similarity coefficient  
  -nt , --ntauts       maximum number of query tautomers to be enumerated in mode all_tauts [default: 100]  
  -mf, --multfile      generate separate output files for every query molecule
  -p, --properties     if specified, calculated molecular properties are written to the output files  
  --filter             specify property to filter screening results  
  --mol_column         Specify name (or position) of mol column [SMILES/InChI] in csv/xlsx file if not automatically recognized  
  --delimiter          Specify delimiter of csv file if not automatically recognized  
  --header             Specify number of row in csv/xlsx file to be used as column names [default: 1, e.g. first row]  
  --pdf                generate a pdf file for all results  
  --simmap             generates similarity maps for supported fingerprints in pdf file  
  --no_chiral          specify if chirality should not be considered  
  --tver_alpha         specify alpha parameter (weighs database molecule) for Tversky similarity [default: 0.5]  
  --tver_beta          specify beta parameter (weighs query molecule) for Tversky similarity [default: 0.5]  

### Detailed Usage

