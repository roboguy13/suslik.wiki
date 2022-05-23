Problems & solutions:

# Abstraction passing in the presence of mutually recursive `predicates`s

## The problem: Termination

Consider

```
predicate A(loc x, pred p)
{
| ... => { p(x) ** B(x, p) ** ... }
}

predicate B(loc y, pred q)
{
| ... => { q(y) ** A(y, q) ** ... }
}

{ A(z, pred(w) => [w, 2] }
void free_A(loc z)
{ emp }
```

The naïve approach to defunctionalizing the application of `A` in the precondition of `free_A` leads to an infinite loop with these steps:

- A new predicate definition `predicate A$0(loc x) { ... }` needs to be generated as a specialization of `A` to the predicate abstraction in `free_A`s post-condition
- In order to create this, we must also specialize `B` to the predicate `p` (which, in this case, is the same abstraction from `free_A`s post-condition)
- To do this, we must generate `predicate B$0(loc y) { ... }`
- However, in order to generate this, we must again specialize `A`. To do this we must generate a new predicate definition `predicate A$1(loc x) { ... }`. This leads us back to the start, resulting an infinite loop.

Recursion can also be considered a special case of mutual recursion here.

## A possible solution

...