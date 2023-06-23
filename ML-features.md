# ML features
Features for dubRE's machine learning models.

## Name classifier
Feature vector for function name binary classifiers.

### Tokens
From `tokens` table:
* token literal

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