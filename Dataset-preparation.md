# Dataset preparation

Steps needed to prepare training and/or testing datasets for dubRE.

## Compilation
Select and compile the wanted binaries. The compiler needs to emit PDB files (e.g. MSVC or rustc).

See [*Symbol demangling*](https://github.com/michal-kapala/dubRE/wiki/Symbol-name-demangling) for details on support for decorated names.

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
2. Label function-string paths in `paths` with [`autolabel_paths.py`](https://github.com/michal-kapala/dubRE/tree/master/scripts#autolabel_pathspy)
3. Manually review the labelled samples and correct false positives.
4. Create function-token `token_paths` table and populate it with **all** function-string paths decomposed into function-token paths where functions have **any** positive paths with [`tpaths.py`](https://github.com/michal-kapala/dubRE/tree/master/scripts#tpathspy).
5. Create `token_paths_positive` table for manual labelling and populate it with **positive** function-string paths decomposed into function-token paths with [`tpaths_pos.py`](https://github.com/michal-kapala/dubRE/tree/master/scripts#tpaths_pospy)
6. Fill in `names_func` column in `token_paths_positive`:
    * `0` for negatives (token is not the function's name)
    * `1` for positives (token is the function's name)
7. Copy the assigned labels back into `token_paths` and delete `token_paths_positive` with [`tpaths_merge.py`](https://github.com/michal-kapala/dubRE/tree/master/scripts#tpaths_mergepy)
8. Balance the dataset with function-token paths of functions that have **no** positive paths. The positive/negative ratio of **root functions** in `token_paths` should be close to 1:1.

See [*Path labelling*](https://github.com/michal-kapala/dubRE/wiki/Xref-paths#path-labelling) for manual labelling process steps.

## Dataset balancing
Raw binary data tends to be highly unbalanced. Equalizing the numbers of positive and negative samples should improve the quality of both datasets.

### Tokens
Majority of the tokens obtained from binaries tends to be negative. Pre-made `pdb` table can be used to equalize the function name token set with undecorated names of the original functions.

### Xref paths
Majority of the function-token cross reference paths tends to be negative too. Because of the large sizes of `paths`, it is feasible to initially choose only paths of the functions with any positive paths, label the paths, then add the same amount of *functions* which do not have any positive paths. This approach narrows the dataset, trading negative samples for dataset balance and ease of manual labelling.

## Data merging
Use [`mergedb.py`](https://github.com/michal-kapala/dubRE/tree/master/scripts#mergedbpy) script to merge single-binary databases into the all-in-one database.

## Data splitting
Use []() to split the merged data into training and test datasets.