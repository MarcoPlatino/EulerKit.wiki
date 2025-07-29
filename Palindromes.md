The palindrome module in EulerKit currently only contains one command, `palindrome`.

## Palindrome
`palindrome` is a command that allows a user to verify whether or not a number is a palindrome, that is, if it is the same both forwards and backwards. It returns a boolean value.

This is an example of a call:
```python
palindrome([number])
```
The `[number]` field is where you insert the number that you want to verify. It must be an integer.

This is some example usage:
```python
from EulerKit import palindromes as pd

x = pd.palindrome(15)
y = pd.palindrome(313)

print(x)
print(y)
```

The code would return this:
```
False
True
```