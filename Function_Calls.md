# Function Calls
* a piece of code that [uses a function](Using_Functions.md) is referred to as a **function call**
* e.g., `print("Hello world")` is a function call
* e.g.,  in the expression `7 * abs(x + 3)`, `abs(x+3)` is a function call
* in order to **evaluate** an expression containing a function call, first the expression(s) inside the parens of the function call is eval'ed, then the function is called with the resulting value(s), then the function is replaced with the **return value** of the function
```python
x = -5
y = 7 * abs(x + 3)
# first x + 3 is eval'ed: -5 + 3 evals to -2
# then abs(-2) is eval'ed: abs(-2) evals to 2
# then 7 * 2 evals to 14
# y stores 14
print(y) # prints 14
```
* the **return value** of a function is the value that the function call evaluates to