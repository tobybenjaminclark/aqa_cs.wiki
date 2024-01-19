# Object Oriented Python
In [Python](https://www.python.org/downloads/), the object-oriented paradigm is supported. This means you can write a program using objects, which contain attributes and methods.

# Lambda Functions
In [Python](https://www.python.org/downloads/), the `lambda` keyword can be used to define an anonymous function. An anonymous function works similarly to a normal function, defined using the `def` keyword - however, `lambda`/anonymous functions do not have to be saved under a name. This allows for in-line definitions, for use in functional style programming with Python. 

To double every element in a list, the `map` function can be used. This higher order function takes a function as the first argument, a list as the second and applies the function to every element in the list. We can define a function `doubleNumber` to do this, and pass it as the first argument - this works perfectly okay, and is a valid program.

```python
# Normal Function
def doubleNumber(num) -> int:
    return num * 2

doubledNumbers = map(add, [1, 2, 3])
```

However, we can also achieve the same result, using a `lambda` function. Here we define `doubleNumber` anonymously, in `lambda x: x * 2`. We have 1 input of `x` (left side of `:`), and the returned expression (right side of `:`) is `x * 2` - meaning that it is semantically identical to the `doubleNumber` function, however saves space and provides more clarity.

```python
# Lambda Function (inline declaration)
doubledNumbers = map(lambda x: x * 2, [1, 2, 3])
```