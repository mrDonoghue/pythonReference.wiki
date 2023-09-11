# elif
* elif is short for "else if"
* elifs can only exist "attached to" an if statement
* we should use if...elif...elif...else pattern whenever we have >= 3 options we want to choose between

## Syntax
```python
if condition1:
    body1 # code to run if condition1 is True
elif condition2:
    body2 # code to run if condition2 is True
elif condition3:
    body3 # code to run if condition3 is True
else:
    else_body # code to run if all conditions are False
```
* note that all `elif` header lines must be the same indentation as the `if` they're attaching to
* the `elif` header line is followed by some number of indented body lines
* there must be at least one line in each `elif` body
* an `if` can have 0, 1, 2, 3, .... `elif`s
* after all the `elif`s an `if` can have 0 or 1 `else`s
  
## Interpretation
* the `condition`s should be [boolean expressions](Boolean_Expressions.md)
* first the `if` condition is evaluated
* if it's `True` the `if` body runs and *all* of that if's `elif`s and `else` are skipped
* if the first condition is `False`, the if body is skipped and the next `elif` condition is evaluated
* if it's `True` that `elif` body runs and *all* of the if's `elif`s and `else` are skipped
* each if/elif condition is evaluated until the first one that's `True` is found
  * that one's body executes and the rest are skipped
* the `else` body only runs when *all* of the if/elif conditions are `False`
