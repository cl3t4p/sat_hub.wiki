# GProx

### `--omega` : float
The omega value for the proximity analysis. *Default value is 1.*

Omega is a parameter that determines the influence of the distance on the weight of the pixel.

`1-(distance/meter_radius)**omega`

---
### `--function` : str
The function used to calculate the proximity analysis. *Default value is `1-(x/r)**o`*

The function can be any mathematical function that takes a single argument and returns a single value.
- `r` is the meter radius 
- `o` is the omega value
- `x` is the distance between the pixel and the center of the proximity analysis.


The function evaluator uses [SymPy](https://www.sympy.org/en/index.html) to evaluate the function.

Remember SymPy when evaluating the function uses the standard python `math` functions. So you can use any of the functions available in the `math` module.

**Important** that the function should return a value between 0 and 1. as it will be truncated to that range.

---
### `--value_map` : str
A value map in the form of `value1,weight1 value2,weight2`. *Default value is predefined for each product.*



Value maps are used to assign weights to different values in the proximity analysis.
The values that are not specified will be assigned a weight of 0.
```py
1,0.5 2,0.8

# Example value map applied to a 3x3
1,4,0
2,3,2
3,2,1

0.5,0,0
0.8,0,0.8
0,0.8,0.5
```