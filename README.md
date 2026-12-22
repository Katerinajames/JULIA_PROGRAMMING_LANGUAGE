# Function Call Demo (function.jl)

A simple Julia project that demonstrates how to define and call a function.




# Function Calling Demo(function_1.jl)

A simple Julia example that demonstrates how to define and call a function with two parameters.

## Description

The code defines the function `f(x, y) = 2x + y`, prints a message, and then displays the result of calling `f(2, 4)`.

  
# Basic Arithmetic Operations in Julia( basic_mathematical_operations.jl)

A simple Julia program that demonstrates the four basic arithmetic operations: addition, subtraction, multiplication, and division.

## Description

The program performs the following calculations and prints the results:

- Addition: `3 + 4`
- Subtraction: `4 - 2`
- Multiplication: `4 * 3`
- Division: `6 / 3`

# Simple For Loop in Julia(for_loop.jl)

A basic Julia example that demonstrates how to use a `for` loop to print numbers from 0 to 10.

## Description

The program uses a `for` loop to iterate from 0 to 10 (inclusive) and prints each number followed by a space.


# Simple While Loop in Julia ( while_loop.jl)

A simple example of a `while` loop in the Julia programming language.

## Description
The code initializes the variable `i` to 0 and increments it by 1 in each iteration, printing its value, until it reaches 10.

# Grade Checker (if_structure.jl)

A simple Julia program that checks if the grade is equal to 20 and prints a success message.

## Description

The program sets a variable `grade` to the value 20 and checks whether it is exactly equal to 20.  
If the condition is true, it prints the message `"Success"`.


# Julia Array Operations Example(array_new.jl)

Simple Julia script demonstrating basic array manipulation using `push!` and `pop!`.

## Description

This script shows how to:
- Create an array
- Add an element to the end of the array (`push!`)
- Remove the last element from the array (`pop!`)
- Print the array after each operation


# Half Each Array Value (In-Place)  (mutating_functions.jl)

Simple Julia example that halves every element of an integer array **in-place**.

## Description

This script defines a mutating function `half_each_array_val!` that divides each element of a `Vector{Int64}` by 2 using integer division (`÷`). The original array is modified directly.


# Test Function with Keyword Argument(optional_parameters.jl)

Simple Julia example demonstrating a function with positional and keyword arguments, as well as multiple return values.

## Description

The function `test_function` takes two required positional arguments (`x` and `y`) and one optional keyword argument (`z` with default value `0`).

- If `z == 0`, it returns the sum and the product of `x` and `y`.
- If `z ≠ 0`, it returns the product of `x`, `y`, and `z`, and the sum of `x`, `y`, and `z`.

# Julia Channel Example (simple_channel.jl)

Simple example demonstrating the use of a buffered `Channel` in Julia.

## Description

This script shows how to:
- Create a buffered channel
- Put values into the channel
- Take a value from the channel
- Close the channel
- Iterate over the remaining values in the channel after it has been closed

# Simple Function Example in Julia (singe_dispatch.jl)

A basic example of defining and calling a mathematical function in Julia.

## Description

This script defines a simple function `f(x) = x² + 1` and evaluates it with both an integer and a floating-point number.


# Recursive Sum Calculation in Julia  (timemacro.jl)

A simple example of a recursive function that calculates the sum of integers from 1 to `n`.

## Description

The function `calculate_sum(n)` computes the sum `1 + 2 + ... + n` using recursion:

- Base case: If `n == 0`, it returns `0`.
- Recursive case: Returns `n + calculate_sum(n-1)`.

The script also uses the `@time` macro to measure the execution time of the function.






