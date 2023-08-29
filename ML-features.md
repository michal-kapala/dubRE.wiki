# ML features
Features for dubRE's machine learning models.

## Name classifier
Feature vector for function name binary classifiers.

### Tokens
From `tokens` table:
* token literal encoded with custom-trained fastText word2vec embedder

## Reference classifier
Feature vector for function-token reference binary classifiers.

### Root functions
From `funcs` table:
* size (number of instructions)
* referrers (unique `from` code xrefs count)
* referees (unique `to` code xrefs count)
* unique string references

### Xref paths
From `paths` table:
* length (reference depth)
* direction (upward/downward)

### Tokens
From `tokens` table:
* literal
* `is_name` label

## Remarks
The following features were considered:
* function's return type
* function's calling convention
* function's signature (type, calling convention and argument list)

The elements of a function signature in IDA are not accessible for every function and their number drastically decreases for stripped binaries, hence the above were dropped during feature selection.