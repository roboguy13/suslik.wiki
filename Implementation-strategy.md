**Goal**: We want to write FP-style specifications in the SuSLik specification language. See [[Motivation]] and [[Bigger Examples]].

# Features to be implemented

1. Higher-order functions at the specification-level. There is a partial implementation of this, which allows functions producing pure formulas and spatial formulas to be passed to inductive predicates.

2. Sequential application of functions at a specification-level. That is, applying a function to the result of another function application. One possible way to do this is to be able to express sequential commands at a specification-level. There is currently an apparent limitation of SuSLik that prevents such things from being written by hand. For more details on this limitation, see [this](https://github.com/roboguy13/suslik/wiki/Suslik-bugs-and-limitations#verify).

3. "Spatial" folds: That is, a fold which produces another data structure. There is already an implementation of folds which produce an `int`.

4. `unfold`

5. Scans (`scanr`, `scanl`). It seems that `scanr` is almost working, but it cannot currently include the original seed value in the result.

6. `zip`

7. `iterate`