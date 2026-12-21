# Function Call Demo (function.jl)

A simple Julia project that demonstrates how to define and call a function.

## Code

```julia
f(x) = x^2
println(f(9))  # Outputs: 81


# Function Definition and Calling in Julia

This is a simple Julia program that demonstrates how to define and call a function.

## Description

The program defines a function `f(x, y)` that calculates `2x + y` and then calls it with the values `2` and `4`.

## Code

```julia
f(x, y) = 2x + y

print("Function calling and result printing\n")
print(f(2, 4))

How to Run

    Make sure you have Julia installed.
    Save the code in a file named main.jl (or any name you prefer).
    Run it using the terminal:

bash

julia main.jl

Expected Output

Function calling and result printing
8

Requirements

    Julia 1.0 or higher

