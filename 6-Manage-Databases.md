## Manage Integrated Databases

As already outlined on Page "Prepare Databases", frequently used databases may be "integrated" into VSFlow. They are then stored in the folder "VSFlow_Databases" in the user's HOME directory ($HOME/VSFlow_Databases) or in the folder "Databases" in the VSFlow repository/installation folder ($Repository/Databases), e.g. the following will download all PDB ligands and store them as file named pdb.vsdb in the "VSFlow_Databases" folder in the HOME directory (see Page "Prepare Databases" for more information):
```bash
vsflow preparedb -d pdb -int pdb
```
You could also integrate the FDA drugs provided in the examples folder, additionally standardize them and generate fingerprints:
```bash
vsflow preparedb -i fda.sdf -int fda -s -f ecfp -np 6
```
You can now use the mode managedb to interact with the integrated databases.

## General Usage

```bash
vsflow managedb {arguments}
```
To show all arguments:
```bash
vsflow managedb -h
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

You can show all integrated databases (that means all .vsdb files in the folder "VSFlow_Databases" in the HOME directory) as follows:
```bash
vsflow managedb -s
```
This will show you a table listing the databases with their name/shortcut, date created, standardized yes or no, canonical tautomer included yes or no, number of conformers per molecule, calculated fingerprints, and total number of compounds.  

You can also move .vsdb files manually to the folder. They are then also considered as "integrated" and are listed when using the above command.  

One advantage of integrated databases is the fact that you can use them from throughout the system by only passing the shortcut/name to -d/--database argument, you do not need to specify the full path.  

You can customize two paths to integrate integrate databases:
```bash
vsflow managedb --set_local new/path/to/integrate/database
```
The above command will change the local database path ($HOME/VSFlow_Databases) to the new path. 
```bash
vsflow managedb --set_global new/path/to/integrate/database/globally
```
This above command will set a global database path. This may be useful if VSFlow is run on a server and some databases should be accessible for different users.   

It is also possible to remove integrated databases directly using VSFlow. Simply pass the database shortcut to the --remove argument:
```bash
vsflow managedb --remove shortcut/name
```
This will also delete the file from the disk, so you could also manually delete the file instead.  

If you have a preferred database, you can also set it as the default database:
```bash
vsflow managedb --set_default shortcut/name
```
Now, if you do not specify the -d/--database argument (in mode substructure, fpsim and shape), this database is used by default.

