# Figurate Number Generation (also called polygonal numbers)
The EulerKit library includes tools to generate lists of figurate numbers, through the `generateFigurateNumbers` command included in the `figuratenumbers` module.

## generateFigurateNumbers
`generateFigurateNumbers` is a command that allows a user to generate a list of figurate numbers.

This is the structure of a call:
```python
generateFigurateNumbers([lower bound], [upper bound], [type])
```
The `[lower bound]` parameter is an integer, and is the lower bound of the range of numbers that you want to generate. The `[upper bound]` parameter is also an integer, and is the upper bound of the range of the value of n that you would like to generate. The `[type]` parameter is a string and is the type of figurate number that you would like to generate. It is not case sensitive. It can be any of the following:
- `triangular` - Generate triangular numbers
- `square` - Generate square numbers
- `pentagonal` - Generate pentagonal numbers
- `hexagonal` - Generate hexagonal numbers
- `heptagonal` - Generate heptagonal numbers
- `octagonal` - Generate octagonal numbers
- `cubic` - Generate cubic numbers
- `tetrahedal` - Generate tetrahedal numbers

This is some example usage of the function:
```python
from EulerKit import figuratenumbers as fn

pent = generateFigurateNumbers(1, 10, "pentagonal")

print(pent)
```

The output of that program would be:
```
[1, 5, 12, 22, 35, 51, 70, 92, 117]
```

> [!WARNING]  
> The command does not generate pentagonal numbers within a certain range, it generates the pentagonal numbers in the order that you specify.
> For example, if you call `generateFigurateNumbers(3, 10, "triangular")` it will generate the first through tenth triangular number.


