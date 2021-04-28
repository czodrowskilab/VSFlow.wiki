### Shape-based Screening

VSFlow contains a tool to screen compound databases based on shape similarity between query molecules and database molecules. For that, the database must contain molecules with 3D information, typically several conformers per molecule. The query molecules can be either 2D or 3D. If the queries are 2D, VSFlow generates one (or more, if desired) energy-minimized 3D conformer(s) for each query molecule. Conformers for the database molecules can be generated with the "preparedb" functionality of VSFlow, if necessary (see Page "Prepare Databases"). The shape screening is done by combining several functionalities implemented in the RDKit. The single steps are outlined in the following:

* Step 1 (if necessary): Generation of 3D conformers (RDKit ETKDGv3) and subsequent optimization and energy-minimization (MMFF94 force field) of the query molecules (if queries are 2D)
* Step 2: Alignment of all conformers of each query molecule to all conformers of every database molecule based on either MMFF94 forcefield parameters or Crippen logP contributions (RDKit Open3DAlign)
* Step 3: Calculating the shape similarity between query and database molecule for all alignments (RDKit rdShapeHelpers), select the most similar conformers for each query/database molecule pair
* Step 4: Calculating a 3D pharmacophore fingerprint for each most similar conformer pair (RDKit Pharm2D)
* Step 5: Calculating the similarity between each most similar conformer pair based on the calculated 3D pharmacophore fingerprints
* Step 6: Combining shape similarity and 3D pharmacophore similarity to a Combo score ((shape similarity + pharmacophore similarity) / 2)
* Step 7: Sorting database molecules based on Combo score

In Step 1, 3D conformers for the 2D query molecules are generated and optimized with the MMFF94 forcefield. A user-specified number of low energy conformer(s) (by default only the lowest energy conformer) are returned for the next steps. In Step 2, all conformers of each query molecule are aligned to all conformers of each database molecule (MMFF94 force field parameters or Crippen atomic logP contributions). In Step 3, for every conformer pair the shape similarity is calculated (TanimotoDist, TverskyShape or ProtrudeDist) and the most similar conformer pair for every query/database molecule pair is selected. In Step 4, for the most similar conformer pair selected in Step 3 a 3D pharmacophore fingerprint is generated and in step 5 the fingerprint similarity is calculated. In Step 6, a "Combo" score is calculated as average of the shape similarity and pharmacophore similarity. This combo score is used to rank the database molecules in Step 7.  

### General Usage

```bash
python vsflow.py shape {arguments}
```
To display the help with all available arguments:
```bash
python vsflow.py shape -h
```
#### Arguments

