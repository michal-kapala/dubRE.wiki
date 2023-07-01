# Dataset preparation

Steps needed to prepare training and/or testing datasets for dubRE.

## Compilation
Select and compile the wanted binaries. The compiler needs to emit PDB files (e.g. MSVC or rustc).

## Decompilation
Analyse all binaries with IDA Pro (full autoanalysis is required). Apply PDB files where feasible - it is optional as PDB information is stored separately in the database. It is worth noting that the choice slightly affects decompilation results, including the number of restored subroutines.

## Data extraction

### PDB
Extract PDB information to JSON file with [PDB parser](https://github.com/michal-kapala/pdb/tree/ground-truth) (use `ground-truth` branch). Import the data into SQLite database using [`pdb.py`](https://github.com/michal-kapala/dubRE/tree/master/scripts#pdbpy) script.

### IDB/i64
Use extraction plugins for IDA to export:
* [strings](https://github.com/michal-kapala/dubRE/blob/master/plugins/string_export.py) (`Shift` + `S`)
* functions ([`Shift` + `F`](https://github.com/michal-kapala/dubRE/blob/master/plugins/func_export.py) followed by [`Shift` + `D`](https://github.com/michal-kapala/dubRE/blob/master/plugins/funcdata_export.py))
* function-string cross reference [paths](https://github.com/michal-kapala/dubRE/blob/master/plugins/xref_export.py) (`Shift` + `X`)

## Data labelling
Use data transformation scripts to generate additional tables and label the samples manually.

#### Tokens
1. Create `tokens` table from `strings` with [`tokenize.py`](https://github.com/michal-kapala/dubRE/tree/master/scripts#tokenizepy)
2. Fill in `is_name` column:
    * `0` for negatives (not a function name)
    * `1` for positives (a function name)
#### Xref paths
1. Delete duplicates made due to recursive calls:
```sql
DELETE FROM paths WHERE func_addr = path_func1 OR (path_func1 = path_func2 AND path_func1 != -1)
```
2. Label function-string paths in `paths` with [`autolabel_paths.py`]().
3. Create function-token `token_paths` table with [`make_tpaths.py`]()
4. Fill in `names_func` column:
    * `0` for negatives (token is not the function's name)
    * `1` for positives (token is the function's name)

See [path labelling](https://github.com/michal-kapala/dubRE/wiki/Xref-paths#path-labelling) for manual labelling process steps.

## Data merging
Use [`mergedb.py`](https://github.com/michal-kapala/dubRE/tree/master/scripts#mergedbpy) script to merge single-binary databases into the all-in-one database.

## Data splitting
Use []() to split the merged data into training and test datasets.