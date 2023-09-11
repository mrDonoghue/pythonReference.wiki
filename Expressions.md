# Expressions

## Examples
* `1` evaluates to the value 1
* `1 + 4 * 2` evaluates tto the value 9
* `"hello " + name` assuming `name` is a variable that stores `"Alice"`, evaluates to the value `hello Alice`
* `"absolute value of " + str(x) + " is " + str(abs(x))` assuming `x` is variable storing `-5`, evaluates to the value `"absolute value of -5 is 5"`

## Notes
- an expression is a piece of code that can be **evaluated** aka turned into a [value](Values.md)
- the simplest expressions are [literals](Literals.md) like `1` `2.7`, `"hello"`, or `True`
- expressions are made of [literals](Literals.md), [variables](Variables.md), [function calls](Function_Calls.md), and [operators](Operators.md) combining simpler expressions
- when python reads a line with an expression, it *evaluates* the expressions and replaces it with the value it evaluates to
- since expressions can be made up of other expressions, this evaluation process proceeds in an order of operations, like math but with more options

