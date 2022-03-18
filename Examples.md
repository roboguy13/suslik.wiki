| Symbol | Meaning |
| --- | --- |
| :clock9: | Ongoing research |
| :heavy_check_mark:| Implemented |
| :x: | Do not implement |

| Name | Status |
| --- | --- |
| [Budget example](#budget) | :clock9: Ongoing research |
| [Network session example](#network-session) | :clock9: Ongoing research |
| [Sortedness property](#sortedness-property) | :clock9: Ongoing research |

# Example ideas for program repair

## <a name="budget"> </a> Budget example

COLA adjustment example from [this paper](https://arxiv.org/abs/1904.13049). There is a redundant field in the data structure that exists to express another "view" into the data (looking at it in terms of weeks vs days).

## <a name="network-session"> </a> Network session example

From [this paper](https://www.cs.sfu.ca/~yuepeng/pubs/pldi21.pdf). A new, redundant, field is added to a data structure to improve efficiency.

## <a id="sortedness-property"> </a> Sortedness property

Convert to and from a sorted data structure (for example, a sorted list or a binary search tree) to an unsorted data structure (for example, a stack). Assume sortedness. The program should break when using the unsorted data structure. Next, find a way to patch the program automatically.

<i>**Note**</i>: [[This potential limitation|Suslik-bugs-and-limitations#sorted]] is relevant here.