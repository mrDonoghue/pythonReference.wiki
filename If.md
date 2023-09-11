# if
* an **if statement** is the simplest conditional and allows us to write a block of code that will only run under some condition

## Syntax
```python
if condition:
    body1 # code to run if condition is True
    body2 # code to run if condition is True
after_body # code that runs no matter what
```
* the first line is called the header and should always be `if`, followed by an expression, followed by a colon (`:`)
* after the header comes an indented block of code called the body
* the first line of code after the body that is the same indentation as the header ends the if statement
* the body must have at least one line

## Interpretation
* the `condition` should be a [boolean expression](Boolean_Expressions.md)
* the body executes only when `condition` evaluates to `True`
* in either case, code execution continues after the if statement


## Examples
```python
if 5 > 3:
    print("5 is greater than 3") # this line will run
print("done") # this line will run
```

```python
print("What is your name?)
name = input()
if name == "MrD":
    print("Hey, that's the name of my creator!") # this line will run if and only if the user said "MrD"
print("Hi " + name) # this line will run no matter what
```




