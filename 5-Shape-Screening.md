## Shape-based Screening

VSFlow contains a tool to screen compound databases based on shape similarity between query molecules and database molecules. For that, the database must contain molecules with 3D information, typically several conformers per molecule. The query molecules can be either 2D or 3D. If the queries are 2D, VSFlow generates one (or more, if desired) energy-minimized 3D conformer(s) for each query molecule. Conformers for the database molecules can be generated with the "preparedb" functionality of VSFlow, if necessary (see Page "Prepare Databases"). The shape screening is done by combining several functionalities implemented in the RDKit. The single steps are outlined in the following:

* Step 1 (if necessary): Generation of 3D conformers (RDKit ETKDGv3) and subsequent optimization and energy-minimization (MMFF94 force field) of the query molecules (if queries are 2D)
* Step 2: Alignment of all conformers of each query molecule to all conformers of every database molecule based on either MMFF94 forcefield parameters or Crippen logP contributions (RDKit Open3DAlign)
* Step 3: Calculating the shape similarity between query and database molecule for all alignments (RDKit rdShapeHelpers), select the most similar conformers for each query/database molecule pair
* Step 4: Calculating a 3D pharmacophore fingerprint for each most similar conformer pair (RDKit Pharm2D)
* Step 5: Calculating the similarity between each most similar conformer pair based on the calculated 3D pharmacophore fingerprints
* Step 6: Combining shape similarity and 3D pharmacophore similarity to a Combo score ((shape similarity + pharmacophore similarity) / 2)
* Step 7: Sorting database molecules based on Combo score

In Step 1, 3D conformers for the 2D query molecules are generated and optimized with the MMFF94 forcefield. A user-specified number of low energy conformer(s) (by default only the lowest energy conformer) are returned for the next steps. In Step 2, all conformers of each query molecule are aligned to all conformers of each database molecule (MMFF94 force field parameters or Crippen atomic logP contributions). In Step 3, for every conformer pair the shape similarity is calculated (TanimotoDist, TverskyShape or ProtrudeDist) and the most similar conformer pair for every query/database molecule pair is selected. In Step 4, for the most similar conformer pair selected in Step 3 a 3D pharmacophore fingerprint is generated and in step 5 the fingerprint similarity is calculated. In Step 6, a "Combo" score is calculated as average of the shape similarity and pharmacophore similarity. This combo score is used to rank the database molecules in Step 7.  

The main usage of the tool may be the screening of query molecules in a single, biologically active conformation – for example ligands from the PDB database – against a database containing compounds in multiple conformations.

## General Usage

```bash
python vsflow.py shape {arguments}
```
To display the help with all available arguments:
```bash
python vsflow.py shape -h
```
### Arguments
* -h, --help            
show this help message and exit  

**Required:**  

* -i , --input          
specify path/name of input file  
**OR**
* -smi , --smiles       
specify SMILES string on command line in double quotes  
* -d , --database       
specify path of the database file [.sdf/.sdf.gz or .vsdb] or specify the shortcut for an integrated database  

**Optional:**  

* -o , --output         
specify name of output file [default: shape.sdf]
* -np , --nproc         
Specify the number of processors to run the application in multiprocessing mode
* -t , --top_hits       
Maximum number of molecules with highest score to keep [default: 10]
* -a , --align_method   
select method for molecular alignment [mmff, crippen], [default: mmff]
* -s , --score          
select score to be used to rank the results
* -c , --cutoff         
if specified, only molecules with score above cutoff value are written to the output files(s)
* --seed                
specify seed for random number generator, for reproducibility
* --keep_confs          
if queries are 2D: number of conformations per query molecule to keep after energy minimization [default: 1]
* --nconfs              
if queries are 2D: maximum number of query conformations to be enumerated [default: 100]
* --boost               
distributes query conformer generation and 3D alignment on all available cores/threads of your system
* --pharm_feats         
select pharmacophore feature definitions to be used for calculation of 3D pharmacophore fps [gobbi, basic, minimal], [default: gobbi]
* --shape_simi          
specify measure to be used to compare shape similarity [tan, protr, tver], [default: tver]
* --fp_simi             
specify measure to be used to calculate similarity from 3D pharmacophore fps[tan, dice, cos, sok, russ, kulc, mcco, tver], [default: tan]
* --tver_alpha          
specify alpha parameter (weighs database molecule) for Tversky similarity [default: 0.5]
* --tver_beta           
specify beta parameter (weighs query molecule) for Tversky similarity [default: 0.5]
* --pdf                 
generate a pdf file for the results with 2D structures and annotations
* --pymol               
generate PyMOL file with 3D conformations for results
* --mol_column          
specify name (or position) of mol column [SMILES/InChI] in csv/xlsx file, if not automatically recognized
* --delimiter           
specify delimiter of csv file if not automatically recognized

## Detailed Usage
To perform a basic shape screening, simply specify an input file for the query molecules and a database file. The database file must contain 3D information for the molecules, the query file can also be 2D:
```bash
python vsflow.py shape -i {.sdf, .xlsx, .csv, .smi, .txt, .ich} -d {.sdf, .sdf.gz, .vsdb}
```
The example file containing all approved drugs downloaded from ZINC database in the examples folder (fda.sdf) contains 3D information for most of the molecules (but not for all). It may be used as the database file, VSFlow will skip the 2D structures in the file. As query, the ligand from PDB entry 2BML (XED.sdf in the examples folder) in its bioactive conformation could be used:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda.sdf -o XED_shapesim
```
It is sufficient to specify a prefix for the output file. The results are always written to an SD file and in case the query file contains multiple molecules, a separate output file for the results of each query molecule is always generated. In the above case, one file named XED_shapesim_1.sdf is generated containing the 10 most similar database compounds with the 3D coordinates of the preferred conformer. Additionally, an SD file containing the 3D coordinates of the query molecule is always generated (named XED_shapesim_1_query.sdf). 

In the above example, only one conformer per molecule is present in the database file. In a typical scenario, the database may contain multiple conformers of the same molecule. VSFlow will interpret conformers in a query SD file as part of a single multi-conformer molecule as long as they are contiguous in the file and have the same canonical SMILES. You can create multiple conformers for a single molecule with the preparedb mode of VSFlow (see Page "Prepare Databases" for more information). The file fda_confs.vsdb in the example folder, containing 20 conformers per molecule (32300 in total), was generated as follows:
```bash
python vsflow.py preparedb -i examples/fda.sdf -o examples/fda_confs -c -np 12
``` 
You can also try this file for a shape search:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim
```
The above search takes a couple of minutes because it is only run on a single core. It is generally recommended to parallelize the shape search on multiple cores using the -np/--nproc argument to speed things up, e.g. on 6 cores/threads:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 6
```
VSFlow takes care you do not use more cores than available on your system. Python's built-in multiprocessing tools are used in the first place for parallelization. However, to further speed things up, it is additionally possible to use all available threads of your machine for the 3D alignment step via the C++ code of RDKit. To do so, simply specify the --boost flag:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 6 --boost
```
**Caveat: Please make sure you do not run other important stuff at the same time because your machine may slow down!**
Parallelizing only the alignment step via RDKit's C++ code is also possible when using only one core:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim --boost
```
You may see how the run time differs for the above examples on your machine.  

By default, the 10 most similar compounds for each query molecule are written to the output SD file. This may be changed with -t/--top_hits argument, e.g. to return the 20 most similar compounds:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -t 20
```
The default method for the alignment of the query conformer(s) to the database conformers is via MMFF atom types and charges. This may be changed to use calculated Crippen atomic logP contributions for the alignment instead with the -a/--align_method argument:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -a crippen
```
The Combo score (see above) is used by default to identify the most similar compounds. The combo score is the mean value of the shape similarity and the 3D pharmacophore fingerprint similarity. Instead, it is also possible to use the shape similarity or 3D pharmacophore similarity on its own via the -s/--score argument:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 -s shape
```
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 -s pharmacophore
```
Instead of simply returning the n most similar compounds, it is also possible to provide a cutoff value (between 0 and 1) for the respective score using the -c/--cutoff argument:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 -s shape -c 0.5
```
In the above case, only database compounds with a Tanimoto shape similarity higher than 0.5 are written to the output file(s), if any.  

The shape similarity is calculated according to the Shape Tanimoto metric by default. Instead, the Shape Protrude (shortcut: protr) or Shape Tversky metric (shortcut tver) may be used with the --shape_simi argument:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 --shape_simi protr
```
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 --shape_simi tver
```
When using the non-symmetrical Shape Tversky metric, the alpha parameter (default = 0.5, weighs the query molecule) and the beta parameter (default = 0.5, weighs the database molecule) can additionally be adjusted, e.g.:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 --shape_simi tver --tver_alpha 0.95 --tver_beta 0.05
```
In a comparable manner, the metric used to calculate the 3D pharmacophore fingerprint similarity can be adjusted independently:

#### Similarity Metrics for 3D pharmacophore fingerprints

* tan: Tanimoto Similarity
* dice: Dice Similarity
* cos: Cosine Similarity
* sok: Sokal Similarity
* russ: Russel Similarity
* kulc: Kulczynski Similarity
* mcco: McConnaughey Similarity 
* tver: Tversky Similarity

Simply pass the respective shortcut to the --pharm_simi argument, for example:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 --pharm_simi dice
```
The pharmacophore fingerprint may be further customized regarding the pharmacophore features to be used for its generation. By default, the pharmacophore definitions by Gobbi et al. are used. It is also possible to use some basic or minimal definitions from the RDKit instead with the --pharm_feats argument, e.g.:
```bash
python vsflow.py shape -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 --pharm_feats basic
```
You can have a deeper look into the pharmacophore definition files (.fdef) in the resources folder in the repository to see which SMARTS are used to define pharmacophores in each case.  

VSFlow offers the possibility to quickly visualize the shape screening results as PDF (--pdf flag) and/or PyMOL (--pymol) file:
```bash
python vsflow.py -i examples/XED.sdf -d examples/fda_confs.vsdb -o XED_sim -np 12 --pdf --pymol
```
The PDF file contains 2D depictions of the molecules. Additionally, the combo score, the shape similarity coefficient and the 3D pharmacophore fingerprint similarity value are annotated. The PyMOL file visualizes the 3D overlay of the query molecule and the returned database molecules.

## Usage with 2D query molecules

The query compounds can also be provided as 2D representations. VSFlow automatically recognizes the 2D structures and generates 3D conformers for them, e.g. it is in principle possible to specify a mixed 2D/3D input file as query (however, this make no real sense). By default, 100 conformers for each 2D query molecule are generated and optimized with the MMFF94 force field. Only the lowest energy conformer is used for the subsequent shape screening by default. This may be changed with the --nconfs and --keep_confs arguments:
```bash
python vsflow.py shape -i examples/sample2D.sdf -d examples/fda.sdf -o sample_shapesim -np 12 --nconfs 300 --keep_confs 5
```
In the above example, 300 conformers are generated and optimized and the 5 conformers with the lowest energy are used for the subsequent shape screening.  

To generate reproducible conformers, a seed for the random number generator can be specified with the --seed argument:
```bash
python vsflow.py shape -i examples/sample2D.sdf -d examples/fda.sdf -o sample_shapesim -np 12 --seed 42
```
It is also possible to directly specify SMILES representations of the query molecules on the command line with the -smi/--smiles argument:
```bash
python vsflow.py shape -smi "CNCCC1=C(C2=CC=CC=C2)C=CN=C1" -d examples/fda.sdf -o sample_shapesim -np 12 --keep_confs 3
```
**Please make sure to put the SMILES in double quotes!**  

