# Prime Number Verification
Using the EulerKit library, you can quickly and efficiently verify whether or not a number is prime. This is done through the `isPrime` function included in the `primes` module.

## isPrime
`isPrime` is a function that verifies if a number is prime by iterating through all divisors up to the square root. It returns either True or False.

This is the structure of a call:
```python
isPrime([number])
```

You replace `[number]` with the actual number that you want to check.

This is some example usage:
```python
from EulerKit import primes

x = primes.isPrime(5)
y = primes.isPrime(4)

print(x)
print(y)
```

This code would return this:
```
True
False
```