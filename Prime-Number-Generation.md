# Prime Number Generation

The EulerKit Library includes 2 functions for generating prime numbers. They are based off of the Sieve of Eratosthenes, which means that generating large quantities of prime numbers can be done very quickly and efficiently

## Examples
This is a collection of some examples to help you get started quickly.

### makePrimeList

makePrimeList is a function that returns a list of prime numbers. It takes 2 arguments, both integers, the starting value of the range (This does not have to be prime) and the ending value of the range (this also does not have to be prime). When it is called, it will return the list of all the primes in the range that you specified.

This is an example of a call:
```python
makePrimeList([int lower bound], [int upper bound])
```
You would replace `[integer lower bound]` with the actual lower bound, and `[integer upper bound]` with the actual upper bound.

This is an example of how it is  used:
```python
from EulerKit import primegeneration as pg # Import the primegeneration file from the EulerKit library

primes = pg.makePrimeList(1, 100) # Generate a list of primes between 1 and 100

print(primes) # Print that list of primes
```

If you run that example code, the output will be as follows:
`[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]`

If there are no primes in the range that you specify, then the function will return a blank list.

### makePrimeFile
This function is very similar to the makePrimeList function, except for the fact that it returns the primes in the form of a txt file seperated by new lines. It takes 3 arguments, the lower bound, the upper bound, and the path to the file that you want to save to. It will overwrite the file. If the file does not exist, it will create a new one in the directory that you specify with the name that you specify.

This is an example of a call:
```python
makePrimeFile([integer lower bound], [integer upper bound], [string path])
```
You would replace `[integer lower bound]` with the actual lower bound, and `[integer upper bound]` with the actual upper bound. You would replace `[string path]` with the path to the file that you want.

This is an example of how it is used:
```python
from EulerKit import primegeneration as pg # Import the primegeneration file from the EulerKit library

pg.makePrimeFile(1, 100, "/home/marco/prime_list.txt") # Generate a file of primes between 1 and 100

```

You would then be able to access that file and inside find something like this:
```
2
3
5
7
11
13
17
...
71
73
79
83
89
97
```

This can then be accessed without having to generate primes at the start of your program again

> [!NOTE]  
> The `makePrimeFile` command is not very necessary unless your solution is very inefficient.
> You should try to first optimize your code before trying to use it.