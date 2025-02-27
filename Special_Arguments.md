# GProx

### `--omega` : float
The omega value for the proximity analysis. *Default value is 1.*

Omega is a parameter that determines how distance influences the weight of a pixel.


Using the default `function` and `omega` value, the result will be a linear decay in the pixel's weight as the distance from the center of the proximity analysis increases.

---
### `--function` : str
The function used to calculate the proximity analysis. *Default value is `1-(x/r)**o`*

The function can be any mathematical function that takes a single argument and returns a single value.
- `r` meter radius 
- `o` omega value
- `x` distance between the pixel and the center of the proximity analysis.


The function evaluator uses [SymPy](https://www.sympy.org/en/index.html) to evaluate the function.

Keep in mind that SymPy uses standard Python math functions when evaluating expressions. Therefore, you can use any function available in the math module.

**Important** The function must return a value between 0 and 1, as it will be truncated to this range.

---
### `--value_map` : str
A value map in the form of `value1,weight1 value2,weight2`. *Default value is predefined for each product.*



Value maps are used to assign weights to specific values in the input data for proximity analysis. Any values not specified in the map will be assigned a weight of `0`.
```py
1,0.5 2,0.8  # Value map definition

# Example value map applied to a 3x3 grid:
# Original values:
1,4,0
2,3,2
3,2,1

# Mapped weights:
0.5,0,0
0.8,0,0.8
0,0.8,0.5
```