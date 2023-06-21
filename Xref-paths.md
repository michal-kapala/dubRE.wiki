## Cross reference paths
Shares of different function-to-string cross reference path types were evaluated to better understand and balance the datasets.

Mixed paths have not been extracted for simplicity - measured cases are down-only and up-only paths. Only **unique** paths were extracted, that is those characterized by a unique key of 4 values:
* root function address
* 1st path node function address
* 2nd path node function address
* target string address

3 middle-sized binaries have been evaluated to estimate average share of different cross-reference types within extracted datasets. 

Let *path length* be a number of function-function edges in cross-reference graph which make a path from the root function to a string.

For each binary and for each subroutine, the following paths were extracted using experimental values for *path length* parameter:
* direct string references (*path length* = 0)
* upward reference paths (*path length* = 1)
* downward reference paths (*path length* <= 2)

##  Type frequency

### Diamond Engine

[Diamond Engine](https://github.com/MayKoder/Diamond-Engine) binary evaluation:
* 2717 decompiled subroutines
* 4032 strings
* 620361 path samples

| Type | Path length | Samples | Share (%)|
|---|---|---|---|
| upward | 1 | 568574 | 91,65 |
| direct | 0 | 5598 | 0,90 |
| downward | 1 | 12884 | 2,08 |
| downward | 2 | 33305 | 5,37 |

### Nginx CLI

[Nginx for Visual Studio 2015](https://github.com/AlexStocks/nginx-vs2015) binary evaluation:
* 2387 decompiled subroutines
* 1894 strings
* 34950 path samples

| Type | Path length | Samples | Share (%)|
|---|---|---|---|
| upward | 1 | 29552 | 84,56 |
| direct | 0 | 1756 | 5,02 |
| downward | 1 | 1225 | 3,51 |
| downward | 2 | 2417 | 6,92 |

### Xash3D

[Xash3D engine](https://github.com/Magic-Nipples/Xash3D-VS2019) binary evaluation:
* 2380 decompiled subroutines
* 7184 strings
* 195629 path samples

| Type | Path length | Samples | Share (%)|
|---|---|---|---|
| upward | 1 | 146611 | 74,94 |
| direct | 0 | 5681 | 2,90 |
| downward | 1 | 12871 | 6,58 |
| downward | 2 | 30466 | 15,57 |

### Average

Average binary evaluation:
* 850940 path samples

| Type | Path length | Samples | Share (%)|
|---|---|---|---|
| upward | 1 | 744737 | 87,52 |
| direct | 0 | 13035 | 1,53 |
| downward | 1 | 26980 | 3,17 |
| downward | 2 | 96654 | 11,36 |

An interesting observation is the number of references by binary type - both game engines differ from CLI tool by an order of magnitude, with all 3 being of similar size (measured as number of subroutines).

Upward references constitute a large majority (about 75-90%) in each binary. To evaluate their relevance for machine learning model predictions we calculate positive conversion rates.

## Positives per path

All positive paths (the ones referencing a string containing root function's name) were labelled. Positive-to-all path conversion rates are: