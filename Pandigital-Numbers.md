Pandigital Numbers play an important role in many Project Euler problems, as such, tools to verify if a number is pandigital exist in the EulerKit library.

## pandigital
`pandigital` is a command that allows you to verify whether a number is pandigital or not. It takes one integer, and outputs a boolean. The integer can be any length, and it will verify if the number is pandigital in respect to that.

This is an example call:
```python
pandigital([number])
```
You replace the `[number]` field with an integer.

This is some example usage:
```python
from EulerKit import pandigital as pd

x = pd.pandigital(143)
y = pd.pandigital(4312)

print(x)
print(y)
```

The program above would output:
```
False
True
```