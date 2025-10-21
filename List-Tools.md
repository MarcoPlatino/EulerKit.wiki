The EulerKit library includes an, in progress, modules with various tools for manipulating lists that you might find useful for Project Euler problems.

### Commands
There are 2 commands. They are both located in the `listtools` module.

#### Number to List
The `listtools` module includes a function to convert a number into a list, separating it at each digit. The function is called `numberToList`.

It always returns a list.

The function takes 1 argument of an integer:

```python
numberToList(num)
```

This is some example usage:

```python
from EulerKit import listtools as lt

x = lt.numberToList(123)

print(x)
```

The output would be:

```
[1,2,3]
```

