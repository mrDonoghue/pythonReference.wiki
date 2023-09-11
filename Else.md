# else
* an else statement is used to execute code if the **condition** of an [if statement](If.md) is **False**
* an else statement can also be used in combination with an [if statement](If.md) and some number of [elif statements](Elif.md) to execute code if none of the conditions are True
* an else statement cannot exist by itself and must "attach" to an if statement

## Syntax
```python
if condition:
    if_body1 # code to run if condition is True
    if_body2 # code runs if condition is True
else:
    else_body1 # code to run if condition is False
    else_body2 # code runs if condition is False
after_body # code that runs no matter what
```
* note that the `else` header line *must* be the same indentation as the `if` its attaching to
* the `else` header line is followed by some number of indented body lines
* there must be at least one line in the else body

## Interpretation
* the `condition` should be a [boolean expression](Boolean_Expressions.md)
* the `if` body executes only when `condition` evaluates to `True`
* the `else` body executes only when `condition` evaluates to `False`
* in either case, code execution continues with the next line of code that is the same indentation as the `if` and `else` headers

## Examples
```python
num = int(input("Enter a number: "))
if num > 0:
    print("That number is positive") # runs only for positive numbers
else:
    print("That number is not positive") # runs for anything where num > 0 evals to False
    # this includes 0 and negative numbers
print(num) # runs either way
```