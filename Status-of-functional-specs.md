
| Symbol | Meaning |
| --- | --- |
| :heavy_check_mark: | Synthesizes apparently correct code |
| :x: | Does not synthesize |
| :grey_question: | Synthesizes "incorrect" code |
| :eight_spoked_asterisk: | Example with an unusual aspect |
| :large_orange_diamond: | Partially working |
| N/A | See notes |

In the directory `examples/functional-specs` as of [this commit](https://github.com/roboguy13/suslik/tree/2b5b05004fab9eb95825dff7950c3bf1a5bd36f6/examples/functional-specs)

| Name | Status | Notes
| --- | --- | --- |
| `append.sus` | :heavy_check_mark: | |
| `append_cons_map.syn` | :x: | |
| `concat.sus` | :heavy_check_mark: | Flatten a list of lists into a list |
| `cons_map.syn` | :heavy_check_mark: :grey_question: | `map (x:)` |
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
| `map-sum.syn` | :heavy_check_mark: :grey_question: :eight_spoked_asterisk: | |
| `maximum.syn` | :heavy_check_mark: | |
| `maximum_map_sum.syn` | :grey_question: | Synthesizes "incorrect" code (no summing) |
| `min_height.sus` | :x: | |
| `mkSingletonList.sus` | :heavy_check_mark: | |
| `natToInt.sus` | :heavy_check_mark: | "Unary naturals" to `int` (essentially a length function, using `foldI`) |
| `replicate.sus` | :x: | |
| `running_sum.sus` | :large_orange_diamond: | Demonstrates `scanr` which partially working (see [this issue](https://github.com/roboguy13/suslik/issues/2)) |
| `self_append.syn` | :x: | |
| `spatial_append.syn` | :heavy_check_mark: | |
| `subseq.sus` | :x: | This uses a `subseq_of` predicate |
| `subseqs.sus` | N/A | Specification incomplete |
| `take.syn` | :grey_question: | Synthesized code seems incorrect |
| `unfold.sus` | N/A | Currently used as a scratchpad |
| `zero-le7.sus` | :heavy_check_mark: | While this synthesizes something that is spec-correct, its behavior might be unexpected |
| `zip.sus` | :x: | |