# Prime Number Generation

The EulerKit Library includes 2 functions for generating prime numbers. They are based off of the Sieve of Eratosthenes, which means that generating large quantities of prime numbers can be done very quickly and efficiently

## Examples
This is a collection of some examples to help you get started quickly.

### makePrimeList

makePrimeList is a function that returns a list of prime numbers. It takes 2 arguments, the starting value of the range (This does not have to be prime) and the ending value of the range (this also does not have to be prime). When it is called, it will return the list of all the primes in the range that you specified.

This is an example of what a call could look like:
```python
from EulerKit import primegeneration as pg # Import the primegeneration file frrom the EulerKit library

primes = pg.makePrimeList(1, 100) # Generate a list of primes between 1 and 100

print(primes) # Print that list of primes
```

If you run that example code, the output will be as follows:
`[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]`