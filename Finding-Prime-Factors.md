The EulerKit library includes a command to find all the prime factors of a number. It is included in the primes module. The command is called `findPrimeFactors`.

## findPrimeFactors
`findPrimeFactors` is a function that uses a recursive approach to find all the prime factors of a number. It takes 2 arguments, although only one is required. Depending on how you call it, it can return all distinct prime factors, or just a list of all the prime factors that a number has.

This is an example call:
```python
findPrimeFactors([number], [type (optional)])
```
The `[number]` parameter is the number that you want to find all the prime factors of, and the `[type (optional)]` parameter is the type of data that you want the function to return. It can be any of the following:
- `"set"` -- Returns a set of all of the distinct prime factors
- `"list"` -- Returns a list of all the prime factors, including duplicates

> [!NOTE]
> By default it returns a set

This is an example of how you could implement it:
```python
from EulerKit import primes

x = primes.findPrimeFactors(644)
y = primes.findPrimeFactors(644, "list")

print(x)
print(y)
```

That program would return this:
```
{2, 23, 7}
[2, 2, 23, 7]
```

2 is not a distinct prime factor in this case, so it only shows up in the set.