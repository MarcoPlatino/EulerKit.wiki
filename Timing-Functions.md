EulerKit has 2 functions to time your programs. One of them is a decorator (`@timer`) that you can put at the beginning of your functions, and the other one is a more comprehensive full programming timer.

## `@timer`
The `@timer` method is put at the beginning of your functions, before you define them, like this:
```python
from EulerKit import timer
import time
@timer
def exampleFunction():
      time.sleep(1)
```

When you call that function, it will print the time that it took to execute, like this:
```python
exampleFunction()
```

Output:
`Function "exampleFunction" executed in 1.0000 seconds`

## `programTimer`
`programTimer` has many more features than `@timer`, such as being able to time the entire execution of a program, or certain sections of one. 

This is an example of the most basic functionality of `programTimer`, timing a program:
```python
from EulerKit import timer

t = programTimer()

t.start()

# Your code here

t.end()

print(t)
```

The program would output something like this:
```
Time Elapsed: 1.4042 seconds
```

> [!NOTE] 
> If you do not like the messages around the output, when you are initiating the `programTimer`, you can pass `False` as a parameter, to disable verbose output.
> 
> ```python
> t = programTimer(False)
> ```

To make the timer directly print the seconds elapsed once you pause the timer, or to make the `end()` method return the amount of seconds elapsed, you can either call the end method as `t.end("print")` or `t.end("return")`.

The `programTimer` has `__enter__` and `__exit__` methods, meaning you can use it as a context manager for a `with` statement.

