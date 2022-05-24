Using "functional-style" specifications, larger examples could be constructed if we can have "function composition." This appears to be impossible currently, though the compositions may be manually implemented.

Furthermore, limitations exist in SuSLik as it currently stands. For example, it is unclear how to implement a `fold` which produces non-base type as its result (that is, not an `int`).

A list of possible examples:

# `subseqs`

This function gives all of the subsequences of the argument list (see, for instance, *Algebra of Programming* by Bird and De Moor, Sec. 5.6). It can be specified like this in Haskell:

```
subseqs = foldr (\x xs -> map (x:) xs ++ xs) [[]]
```

This could correspond to a SuSLik specification like this:

```
{ sll(xs0, s) ** y :-> 0 }
void subseqs(loc xs0, loc y)
{ sll(xs0, s) ** y :-> r **
   foldr(r, s
     ,pred(x, xs) =>
        append(map_set(pred(currS, newS) => newS =i {x} ++ currS
                      ,xs)
              ,xs)
     ,singleton_list_of_lists({})
     ,xs0) }
```

This example, as written above, requires at least the following features which do not appear to currently exist in SuSLik:

1. Composition of specification-level "functions" (which are given as inductive predicates)
2. A `fold` which can produce a list.
3. Nested `pred` abstractions