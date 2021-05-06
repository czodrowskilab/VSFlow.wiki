## Manage Integrated Databases

As already outlined on Page "Prepare Databases", frequently used databases may be "integrated" into VSFlow. They are then stored in the folder "VSFlow_Databases" in the user's HOME directory ($HOME/VSFlow_Databases) or in the folder "Databases" in the VSFlow repository/installation folder ($Repository/Databases), e.g. the following will download all PDB ligands and store them as file named pdb.vsdb in the "VSFlow_Databases" folder in the HOME directory (see Page "Prepare Databases" for more information):
```bash
python vsflow.py preparedb -d pdb -int pdb
```
You could also integrate the FDA drugs provided in the examples folder, additionally standardize them and generate fingerprints:
```bash
python vsflow.py preparedb -i fda.sdf -int fda -s -f ecfp -np 6
```
You can now use the mode managedb to interact with the integrated databases.

## General Usage

```bash
python vsflow.py managedb {arguments}
```
To show all arguments:
```bash
python vsflow.py managedb -h
```

### Arguments

* -h, --help      
show this help message and exit
* -s, --show      
show currently integrated databases in VSFlow
* --set_default   
specify name/shortcut of database to be set as default
* --remove        
specify name/shortcut of database to be removed
* --set_global    
change path of folder were integrated databases which should be shared between different users are stored. Useful if VSFlow runs on a server. Default path is path/to/repository/Databases
* --set_local     
change path of folder where the user's integrated databases are stored, default is $HOME/VSFlow_Databases

## Detailed Usage

You can show all integrated databases (that means all .vsdb files in either the folder "VSFlow_Databases" in the HOME directory or in the folder "Databases" in the repository folder) as follows:
```bash
python vsflow.py managedb -s
```
This will show you a table listing the databases with their name/shortcut, date created, standardized yes or no, canonical tautomer included yes or no, number of conformers per molecule, calculated fingerprints, and total number of compounds.  

You can also move .vsdb files manually to both folders. They are then also considered as "integrated" and are listed when using the above command.  

One advantage of integrated databases is the fact that you can use them from throughout the system by only passing the shortcut/name to -d/--database argument, you do not need to specify the full path.  

Both paths can be changed/customized:
```bash
python vsflow.py managedb --set_local new/path/to/integrate/database
```
The above command will change the local database path ($HOME/VSFlow_Databases) to the new path. 
```bash
python vsflow.py managedb --set_global new/path/to/integrate/database/globally
```
This above command will change the global database path ($Repository/Databases) to the new path.  

It is also possible to remove integrated databases directly using VSFlow. Simply pass the database shortcut to the --remove argument:
```bash
python vsflow.py managedb --remove shortcut/name
```
This will also delete the file from the disk, so you could also manually delete the file instead.  

If you have a preferred database, you can also set it as the default database:
```bash
python vsflow.py managedb --set_default shortcut/name
```
Now, if you do not specify the -d/--database argument, this database is used by default.

