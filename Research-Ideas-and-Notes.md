# Example ideas for program repair

## Sortedness property

Convert to and from a sorted data structure (for example, a sorted list or a binary search tree) to an unsorted data structure (for example, a stack). Assume sortedness. The program should break when using the unsorted data structure. Next, find a way to patch the program automatically.

# Setting the stage for fusion & deforestation in Suslik program repair

[Fusion](https://www.cs.ox.ac.uk/people/ralf.hinze/publications/IFL10.pdf) is a technique for eliminating intermediate data structures, particularly those which are generated and then immediately consumed.

## Description of the problem

Consider a Suslik function

```
void f(loc x)
  { A(x) }
  { B(x) }
{
  ...
}
```

which we want to update to use new data structures `A'` and `B'`:

```
void f'(loc x)
  { A'(x) }
  { B'(x) }
{
  ?
}
```

where we have the four functions:

```
upgrade_A : A -> A'      to_A : A' -> A
upgrade_B : B -> B'      to_B : B' -> B
```

such that the following two triangles both commute:

```
       upgrade_A              upgrade_B
        A ---> A'                B ---> B'
         \     | to_A             \     | to_B
       id \    v                id \    v
           `-> A                    `-> B
```

that is, these two equations hold:

```
     to_A . upgrade_A = id       to_B . upgrade_B = id
```

Note that the new data structures will often have new fields, which do not have
a equivalent in the old data structure. This is why these function pairs are not
isomorphisms and instead satisfy the weaker condition given above.

Given this, we can provide a naive implementation of `f'`:

```
void f'(loc x)
  { A'(x) }
  { B'(x) }
{
  to_A_M(x);
  f(x);
  upgrade_B_M(x);
}
```

(Where the `*_M` versions of the functions mutate the value at the memory location that their argument points to. These impure procedures are for demonstration purposes, here.)
