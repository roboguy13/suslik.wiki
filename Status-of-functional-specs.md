
| Symbol | Meaning |
| --- | --- |
| :heavy_check_mark: | Synthesizes apparently correct code |
| :x: | Does not synthesize |
| :grey_question: | Synthesizes "incorrect" code |
| :eight_spoked_asterisk: | Example with an unusual aspect |
| N/A | See notes |

In the directory `examples/functional-specs` as of [this commit](https://github.com/roboguy13/suslik/tree/ed79f4ee18f66dbac056a7190d3048de0b24b2f0/examples/functional-specs)

| Name | Status | Notes
| --- | --- | --- |
| `append.sus` | :heavy_check_mark: | |
| `append_cons_map.syn` | :x: | |
| `cons_map.syn` | :heavy_check_mark: :grey_question: | |
| `div.sus` | :x: | Filename should be updated |
| `duplicate.syn` | :heavy_check_mark: | |
| `filter.sus` | :x: | |
| `flatten_leaf_tree.sus` | :x: | |
| `flatten_leaf_tree.syn` | :x: | |
| `fold.sus` | :heavy_check_mark: | |
| `foldMap.sus` | :heavy_check_mark: | |
| `free_leaf_tree.syn` | :heavy_check_mark: | |
| `intToNat.sus` | N/A | Spec not yet done (ints to unary naturals) |
| `lookup.syn` | :x: | |
| `map-times2.sus` | :heavy_check_mark: :eight_spoked_asterisk: | The code is partially given in the file. Synthesis fills in the hole |
| `map-sum.syn` | :grey_question: | Synthesized code has unexpected behavior (does not sum) |
| `maximum.syn` | :heavy_check_mark: | |
| `maximum_map_sum.syn` | :grey_question: | Synthesizes "incorrect" code (no summing) |
| `min_height.sus` | :x: | |
| `mkSingletonList.sus` | :heavy_check_mark: | |
| `natToInt.sus` | :heavy_check_mark: | "Unary naturals" to `int` (essentially a length function, using `foldI`) |
| `replicate.sus` | :x: | |
| `self_append.syn` | :x: | |
| `spatial_append.syn` | :heavy_check_mark: | |
| `subseq.sus` | :x: | This uses a `subseq_of` predicate |
| `subseqs.sus` | N/A | Specification incomplete |
| `take.syn` | :grey_question: | Synthesized code seems incorrect |
| `unfold.sus` | N/A | Currently used as a scratchpad |
| `zero-le7.sus` | :heavy_check_mark: | While this synthesizes something that is spec-correct, its behavior might be unexpected |
| `zip.sus` | :x: | |