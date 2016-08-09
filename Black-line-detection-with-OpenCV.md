In this page, a line detection algorithm is considered.

##1. Extract the black part
###1. Calculate the distance between RGB
First, calculate the distance between RGB because the black color's value of R, B and G seems to be equal.
The distance can be calculated by
```math
d = \sqrt{(R - G)^2 + (R - B)^2 + (G - B)^2}
```