| Symbol | Meaning |
| --- | --- |
| :book: | Ongoing research |
| :clock9: | Ongoing implementation |
| :heavy_check_mark: | Implemented fix |
| :large_blue_diamond: | Working as intended |

| Name | Kind | Status |
| --- | --- | --- |
| [Sorted data structures require hard-coded bounds](#sorted) | Limitation | :book: Ongoing research |
| [No higher-order predicates](#higher-order) | Limitation | :heavy_check_mark: :eight_spoked_asterisk: |

:eight_spoked_asterisk: Partially implemented with some limitations (no nested predicate abstractions, cannot use inductive predicates as predicate abstractions, cannot use predicate abstractions in inductive definitions)

#  <a name="sorted"> </a> Limitation: Sorted data structures require hard-coded bounds (?)

See [these lines](https://github.com/roboguy13/suslik/blob/86d9fda6e40e502501589862efefaace913d28ec/examples/predicates.def#L17-L18) from the definition of a sorted list inductive predicate

# <a name="higher-order"> </a> ~~Limitation:~~ No higher-order predicates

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
  { pred_list((λv. v > 3), x, vals1) }
  {  ... maybe something goes here to relate vals1 and vals2 ...
       ;
     pred_list((λv. v % 2 == 0), x, vals2)
  }
{
  ??
}
```

This takes in a list of values greater than 3 and changes the list to contain only even numbers (one possible implementation is to simply multiply every element by 2). The restriction on the precondition is just for the sake of demonstration, to have two different constraints.

This example could be "preprocessed" to generate the following Suslik code that only has “first-order” predicates[^1]:

```
predicate pred_list_gt_3(loc x, set vals)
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
    pred_list_gt_3(nxt, vals1)
  }
}

predicate pred_list_even(loc x, set vals)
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
    pred_list_even(nxt, vals1)
  }
}

void example1(loc x)
  { pred_list_gt_3(x, vals1) }
  { pred_list_even(x, vals2) }
{
  ??
}
```

This does not cover the case where the predicate closes over a variable, however.

Consider

```
void ensureAtLeast(int minVal, loc x)
  { list(x, vals1) }
  { pred_list((λv. v >= minVal), x, vals2) }
{
  ...
}
```

One potential solution is to expand the above transformation to include any variables that are closed over, for example by generating this:

```
predicate pred_list_ge(int minVal, loc x, set vals)
{
| x == 0 => { vals =i {} ; emp }
| not (x == 0) =>
  {
    vals =i {v} ++ vals1
    && v >= minVal
      ;
    [x, 2] **
    x :-> v **
    x :-> nxt **
    pred_list_ge(minVal, nxt, vals1)
  }
}

void ensureAtLeast(int minVal, loc x)
  { list(x, vals1) }
  { pred_list_ge(minVal, x, vals2) }
{
  ...
}
```

## Example usage

In trying to implement the budget example from [this paper](https://arxiv.org/abs/1904.13049), we might want to have a specification like this where `dayUpdate` is a binary relation between `d` and `d1`:

```
predicate budget(loc x, relation dayUpdate, set dayVals, set weekVals)
| x == 0 => { dayVals =i {} /\ weekVals =i {} ; emp }
| not (x == 0) =>
    { dayVals =i {d1} ++ dayVals1 /\ weekVals =i {w1} ++ weekVals1
        /\ w1 == 7*d1 /\ dayUpdate(d, d1)
        /\ w == 7*d
        ;
       [x, 2] **
       x :-> p ** (x+1) :-> nxt **
       [p, 2] **
       p :-> d ** (p+1) :-> w **
       budget(nxt, dayUpdate, dayVals1, weekVals1)
    }
}

void adjustForCOLA(loc x, int cola)
  { budget(x, (λ(new_d, old_d). new_d == old_d),      dayVals,  weekVals) }
  { budget(x, (λ(new_d, old_d). new_d == cola*old_d), dayVals1, weekVals1) }
{ ?? }
```

The `relation` construct could be implemented similarly to the `pred` construct mentioned above.

[^1]: Note that name mangling would likely need to be used in a robust implementation of this preprocessing step, but here has been omitted and more readable names have been given.