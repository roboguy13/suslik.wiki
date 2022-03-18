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