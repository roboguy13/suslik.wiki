| Symbol | Meaning |
| --- | --- |
| :clock9: | Ongoing research |
| :white_check_mark: | Implemented |
| :x: | Do not implement |

| Section | Status |
| --- | --- |
| [Sortedness example](#sortedness-property) | :clock9: Ongoing research |
| [Develop approach for fusion in Suslik repair](#prepare-fusion) | :clock9: Ongoing research |



# Example ideas for program repair

## Sortedness property <a id="sortedness-property"> </a>

Convert to and from a sorted data structure (for example, a sorted list or a binary search tree) to an unsorted data structure (for example, a stack). Assume sortedness. The program should break when using the unsorted data structure. Next, find a way to patch the program automatically.

# Setting the stage for fusion & deforestation in Suslik program repair <a id="prepare-fusion"> </a>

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

The approach often taken for fusion is to use a system of rewrite rules. This cannot be easily applied to Suslik in its original form, as it is expression-based and assumes purity. However, it could be applied to monadic expressions and there is a potential straightforward transformation from Suslik code into a monadic representation.

Then, rewrite rules can be expressed in terms of this monadic representation. This is similar to the approach taken in [the paper by Mark Grebe, Andy Gill and me (David) on rewriting a shallow DSL](https://dl.acm.org/doi/10.1145/3136040.3136048) (in particular, see the last rewrite rule at the end of page 5).

## A simple monadic representation of Suslik code

Consider the example

    void swap(loc x, loc y)
    {
      let a2 = *x;
      let b2 = *y;
      *y = a2;
      *x = b2;
    }

This can be translated to

    swapM x y = do
      a2 <- read x
      b2 <- read y
      write y a2
      write x b2

        |
        | Desugaring to (>>=)
        |
        v

    swapM' x y =
      read x >>= \a2 ->
      read y >>= \b2 ->
      write y a2 >>= \() ->
      write x b2

## Some rewrite rules

To prepare to fuse, we need to get applications of a pair of conversion functions to be "close together."