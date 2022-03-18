# Limitation: Sorted data structures require hard-coded bounds (?)

# Limitation: No higher-order predicates (maybe this is a good limitation?)

It seems like there are use-cases for higher-order predicates (or, alternately, a way to quantify a predicate over a data structure in the logic language: "This property holds for all values in this data structure," etc), for example

```
predicate pred_list(pred p, loc x, set vals)
{
| x == 0 => { vals =i {} ; emp }
| not (x == 0) =>
  {
    vals =i {v} ++ vals1
    && p(v)
      ;
    [x, 2] **
    x :-> v **
    x :-> nxt **
    pred_list(p, nxt, vals1)
  }
}
```

Then we can reuse this predicate to represent data structures like "lists of only even numbers" or "lists that only contain values greater than 3."

I believe something very similar to [defunctionalization](https://spivey.oriel.ox.ac.uk/proglan/Defunctionalization) could be used to implement this feature in a straightforward way.

For instance, consider the following code using the above definition of `pred_list`:

```
void example1(loc x)
  { pred_list((λv. v > 3), x) }
  { pred_list((λv. v % 2 == 0), x) }
{
  ??
}
```

This takes in a list of values greater than 3 and changes the list to contain only even numbers (one possible implementation is to simply multiply every element by 2). The restriction on the precondition is just for the sake of demonstration, to have two different constraints.

This example could be "preprocessed" to generate the following Suslik code[^1]:

```
predicate pred_list_gt_3
{
| x == 0 => { vals =i {} ; emp }
| not (x == 0) =>
  {
    vals =i {v} ++ vals1
    && v > 3
      ;
    [x, 2] **
    x :-> v **
    x :-> nxt **
    pred_list_gt_3(p, nxt, vals1)
  }
}

predicate pred_list_even
{
| x == 0 => { vals =i {} ; emp }
| not (x == 0) =>
  {
    vals =i {v} ++ vals1
    && v % 2 == 0
      ;
    [x, 2] **
    x :-> v **
    x :-> nxt **
    pred_list_even(p, nxt, vals1)
  }
}

void example1(loc x)
  { pred_list_gt_3(x) }
  { pred_list_even(x) }
{
  ??
}
```

This does not cover the case where the predicate closes over a variable, however.

[^1]: Note that name mangling would likely need to be used in a robust implementation of this preprocessing step, but here has been omitted and more readable names have been given.