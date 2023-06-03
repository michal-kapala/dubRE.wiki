# Tokenization of unstructured text from IDB

High-level steps are:
1. Operator identifier structuring (e.g. `operator >>`)
2. Template lists structuring (e.g. `<unsigned int,0,0,4>`)
3. Full-token pattern matching:
- constructors (e.g. `oo2::vector_storage_a<unsigned char>::vector_storage_a<unsigned char>`)
- destructors (e.g. `oo2::vector_storage_a<oo2::entropyset>::~vector_storage_a<oo2::entropyset>`)
- operators (e.g. `oo2::index_and_count::operator>`)
- regular functions/methods (e.g. `PFromRva<char const *>`)
4. Token number reduction:
- path-like literal structuring (e.g. `c:\a\b/c.d`)
- non-ASCII token grouping
5. Split on unused special characters

## Metatokens

Metatoken is a working name for a text token of varying complexity used in the structuring and pattern matching processes.

Examples:
- `%`
- `::~`
- `ź`
- `_name123`
- `operator ++`
- `<FCell const &>`
- `/a/b/c/d.e`
- `oo2net::vector<int>::~vector<int>`


## Constructor/destructor structuring
After joining metatokens into tokens, in a token list:
- find **rightmost** :: or ::~  at index i
- start checking symetrically
	- if tokens[i - 1] = tokens[i + 1] (ident-likes)
	- if tokens[i - 1] is templating, check: tokens[i - 2] == tokens[i+1] && tokens[i - 3] == tokens[i+2] == space (x<...>::(~)x pattern)
	
## Template argument list structuring
Happens after initial operator name structuring. To find a template-like in metatoken list:
- find > at index i with `::`, `::~` or EOS at index i+1
- set templ_depth to 1
- while not at beginning and templ_depth > 0, parse from > to the left:
	- if > found, templ_depth++
	- if < found, templ_depth--
		if templ_depth == 0, break from the loop and add a template list token
	- else add mt to template-like's metatoken list
- if reached the beginning with templ_depth > 0, pass the tokens unchanged for further structuring

### List of characters/keywords disallowed in template args literal

Unofficial, personal deduction; [math operators](https://en.cppreference.com/w/cpp/language/template_parameters) can be used in instantiation of templated types, but not their definitions - out of scope for this tool.
- `!`
- `.`
- `~`
- `operator`
- `=`
- `+`
- `-`
- `/`
- `\`
- `:` (only as `::`)
- `;`
- `?`
- `|`
- `%`
- `^`
- `
- `new`
- `delete`
- `@`
- `#`
- `$`
- `{`
- `}`
- non-ASCII letters (like `ą`)

## Pattern matching

Pattern matching was used to identify function name-like literals and preserve them as single, unsplittable tokens.

Below there's a list of structural function name patterns in pseudo-regex notation.

- `i` - identifier-like
- `t` - template-like
- `o` - operator id
- `sr` - scope res
- `dsr` - destructor sr
- `[]` - optional metatoken/group
- `*` - zero or more
- `+` - one or more

### Constructors

```
[i, [t], sr]* i, sr, i
[i, [t], sr]* i, t1, sr, i, t1 [t2]
```

### Destructors

```
[i, [t], sr]* i, dsr, i
[i, [t], sr]* i, t1, dsr, i, t1, [t2]
```

### Operators

```
[i, [t], sr]* o
```

### Regular functions

```
[i, [t], sr]* i
[i, [t], sr]* i, t
```

### Special cases

Examples of excluded special name patterns found in IDB text:
- `FVulkanDynamicRHI::RHIVirtualTextureSetFirstMipVisible::<lambda_099b15727803c2e39fa5e859fd2f7e64>::operator ()`

## Splitting
Token splitting happens after all kinds of wanted tokens have been structured and grouped.

### Split-on characters

- space
- `
- `~`
- `!`
- `@`
- `$`
- `%`
- `^`
- `&`
- `*`
- `(`
- `)`
- `-`
- `+`
- `=`
- `|`
- `{`
- `}`
- `[`
- `]`
- `;`
- `:` (path-like exception)
- `\` (path-like exception)
- `/` (path-like exception)
- `.` (path-like exception)
- `'`
- `"`
- `?`
- `<`
- `>`
- `,`

