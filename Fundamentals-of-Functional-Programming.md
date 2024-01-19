# What is Functional Programming
Functional Programming is a programming style that sees computation as the evaluation of mathematical functions, steering clear of changing internal states and mutable data. It's gaining popularity and is widely used in industries like banking, data analysis, finance, and more. [Haskell](https://www.haskell.org/) is the most notable example of a Functional Language, however other notable examples include [oCaml](https://ocaml.org/), and the practical [Erlang](https://www.erlang.org/).

> In addition to this, the main language used in this guide, [Python](https://www.python.org/downloads/), also supports a functional style, with snippets being provided in-case you want to apply functional style programming in your project.

## What is a Mathematical Function?
A mathematical function is a relation between a set of inputs and corresponding outputs, where each input produces a specific output. One example of this could be `f(x) = x * 2` where `f` is the function identifier, `x` is a parameter, and `x * 2` is the calculated result. Mathematical functions can also take more than one argument, i.e. `f'(x, y) = x * y` where `f'` is the identifier, `x` & `y` are parameteres, and `x * y` is the calculated result.

When evaluating a function to determine it's output, you substitute `x` for the passed parameter i.e. `f(1) = 1 * 2` returns `1`. For evaluating a function with multiple parameters, substitute the relevant identifier for the relevant parameter i.e. for `f'(1, 2) = 1 * 2`, `x` has been substituted for the first parameter `1`, and `y` has been substituted for the second parameter `2`.

> In the context of **Functional Programming**, functions are akin to these mathematical functions. These functions can be seen as `pure` as > > the result is solely determined by the inputs, rather than an internal or external state.

## What is Internal State?
Internal state refers to the data held within a program during its execution. In Functional Programming, limiting or eliminating internal state is encouraged to enhance clarity and predictability. In essence **a function output should solely be determined by it's inputs** for that function to be `pure` i.e. given the same set of input parameters, a pure function will always produce the same output.

The following [Python](https://www.python.org/downloads/) code is an example of an impure function - this is because the output is partially derived from `account_balance`, which is a global variable that is **not passed as a function input**.

```python3
account_balance: int = 1000

# Impure (as has reference to global variable account_balance)
def deduct_amount(amount: int) -> int:
    global account_balance
    account_balance = account_balance - amount
    return account_balance
```

In contrast, this [Python](https://www.python.org/downloads/) code is an example of the `pure` version of this function - meaning the output is directly reliant on inputs. To achieve this the `account_balance` variable is passed as a parameter, rather than accessed through a global variable.

```python3
# Pure (output solely determined on input)
def deduct_amount(account_balance: int, amount: int) -> int:
    return (account_balance - amount)
```

## Domain & Co-Domain Principles
The domain represents a collection of input values selected for the function, whereas the co-domain is a collection of potential output values chosen for the function. A function serves as a mapping from a set of inputs, referred to as the domain, to a set of potential outputs, identified as the co-domain. The following is a [Haskell](https://www.haskell.org/) function to demonstrate this.

```haskell
square :: Int -> Int
square x = x * x
```

1. **Domain:** The domain of the function `square` is the set of all integers (`Int` in Haskell). Any integer can be an input to this function.
2. **Co-domain:** The co-domain is also the set of all integers (`Int` in Haskell). This represents all possible values that the function could output.
3. **Mapping:** The function `square` maps each integer from its domain to its square in the co-domain. For instance, if the input is `2`, the output is `4`; if the input is `-3`, the output is `9`, and so on.



## What is data mutability?
Data mutability involves the ability of data structures to be altered after their creation. In Functional Programming, immutability is favored. Consider a list of numbers; instead of modifying the list directly, a new list is created with the desired changes, preserving the original list unchanged.

# Writing Basic [Haskell](https://www.haskell.org/) Functions

## Composition of Functions in [Haskell](https://www.haskell.org/)

### Function Declaration
A basic [Haskell](https://www.haskell.org/) function declaration consists of the function name, its inputs (parameters), and the expression that calculates the output. Haskell supports more complex ways of declaring functions, including `let` & `do` syntax, however these are out of scope for this. If you're interested, more information can be found on the [Haskell Website](https://www.haskell.org/). An example of a function to square a number `x` can be seen below.

```haskell
squareNumber x = x * x
```

Here, `squareNumber` is the function name, `x` is the input parameter, and the output is calculated by multiplying x with itself (`x * x`). To test the function, `squareNumber 5` can be called, and should return `25`.

### Type Signature
The type signature of a function explicitly declares the types of its inputs and output. This is required since [Haskell](https://www.haskell.org/) is a **statically-typed language** meaning types of variables should be explicitly provided, and known at compile-time. It appears directly above the function, an example can be seen below.

```haskell
squareNumber :: Int -> Int      -- Type Signature
squareNumber x = x * x          -- Function Declaration
```

# Functional Programming Concepts

## Function Application
Function application is the process of applying a function to its arguments to obtain a result. In functional programming languages, including Haskell, function application is denoted by simply juxtaposing the function and its arguments without using parentheses or commas.

```haskell
-- Function definition
add :: Int -> Int -> Int
add x y = x + y

-- Function application
result :: Int
result = add 3 5
```

## Partial Function Application
Partial function application is a concept in functional programming where you create a new function by fixing a certain number of arguments of an existing function. In other words, you partially apply a function by providing some of its arguments, resulting in a new function that takes the remaining arguments.

```haskell
-- Original function
add :: Int -> Int -> Int
add x y = x + y

-- Partial application (y is fixed as 5)
addFive :: Int -> Int
addFive x = add x 5
```

## Writing Functional Programs

## Concept of Functions as First-class Objects & Higher Order Functions
In the Functional Programming Paradigm, functions are considered **first-class objects**. This means that in addition to being able to calculate output from a set of inputs. In addition to this, they can also be:
* Assigned to Variables
* Passed as Arguments
* Returned from Functions

From this concept, a **higher order function is a function that takes one or more functions as arguments, or returns a function as its result**.

For example, if we can declare a function `doubleNumber` that takes an argument `x`, which is an `Int` and returns `x * 2`, which is also an `Int`. Calling `doubleNumber 5` would return `10`, as `x` is substituted for the input of `5` and then multiplied by the constant `2`.

```haskell
-- Declaring a function to double a number
doubleNumber :: Int -> Int
doubleNumber x = x * 2
```

To demonstrate the idea of functions as first-class objects, we can declare a **higher order function** `applyFunction`. This function takes another function, and an argument to that function as inputs, applies the given function (`f`) to the given argument (`x`) and returns the result. The inputs are defined as following:
* `f` which is a function that takes an `Int` as input, and outputs an `Int`.
* `x` which is an Int

When we call `applyFunction doubleNumber 5`, the function `applyFunction` is passed as `f`, and the Integer `5` is passed as `x`. The function then applies `f` to `x`, or in this case `doubleNumber` to `5` and returns the result (`10`).

```haskell
-- Declaring a function to apply a function `f` to an argument `x`
applyFunction :: (Int -> Int) -> Int -> Int
applyFunction f x = f x
```

This is useful in making code less repetitive and more modular - attributes that are valued in the Functional Paradigm. One specific example of this, is the inbuilt `map` function. This higher-order function takes a function, and a list - it applies the function to all elements in the list, and returns the resulting list. This is explained more under Lists, however an example is given below.

```haskell
map doubleNumber [1, 2, 3]
[2, 4, 6]
```

> In [Python](https://www.python.org/downloads/), functions are also considered **first class objects**. The idea of passing functions as arguments in Python can be explained more in the Introduction to Python section. In extension to this, Python also promotes the functional style, by supporting the `map`, `foldl` and `reduce` functions.

# Lists in Functional Programming
Lists are defined recursively in Haskell.

## The Cons Operator `:`
The cons operator : is used to construct a list by adding (prepending) an element to the front of an existing list.

```haskell
-- Prepending a list using the cons : operator
demoList = 1 : [2, 3]
[1, 2, 3]
```

The cons operator `:` can also be used to create a list, from the empty list (`[]`). 

```haskell
-- Creating a list using the cons : operator
demoList' = 1 : 2 : 3 : []
[1, 2, 3]
```

## The `Foldl`/`Reduce` function.
The `foldl` function, short for "fold left," is a higher-order function in Haskell used for reducing a list to a single value by repeatedly applying a function to the elements from the left. The following function takes takes 2 numbers, adds them and returns the result. The function `sumList` takes a list `numList` and uses `foldl` to apply `addNumbers` to `numList`.

> **Why is there a `0` at the end?**<br>
> 0 is the initial accumulator value. When you fold over a list using foldl, you start with an initial accumulator value that is used in the first application of the folding function.
> In the case of summing a list, the accumulator represents the running total. By starting with an initial accumulator value of 0, you are adding each element of the list to the running total.

```haskell
-- Add 2 Numbers
addNumbers :: Int -> Int
addNumbers x y = x + y

-- Sum of all of the elements in a list
sumList :: [a] -> a
sumList numList = foldl numList addNumbers 0
```

## The `Map` Function
The `map` function is a higher-order function in Haskell that applies a given function to each element of a list, producing a new list of the results. The following function, `doubleNumber` takes a number, `x`, and returns `x * 2`. 

```haskell
-- Multiply a number by 2
doubleNumber :: Int -> Int
doubleNumber x = x * 2
```

From this, we can declare another function to double a list of numbers, `doubleList` that takes 1 input `numList` (the list of numbers to double) and returns a new list. The `doubleList` function uses the inbuilt higher order function `map` to apply `doubleNumber` to each element in the input list numList

```haskell
-- Apply multiplyByTwo to all elements in a list
doubleList :: [Int] -> [Int]
doubleList numList = map doubleNumber numList
```

> It also should be noted that [Python](https://www.python.org/downloads/) features a `map` function that you can use in your code. The higher order function in Python, can be used similarly to that in Haskell. The following code uses the `map` function to convert a list of strings, into a another list, where each element is the length of the corresponding string, by passing in `len` as the function i.e.
>```python
># Get length of strings using `map` function
>lengths = map(len, ('apple', 'banana', 'cherry'))
>```

