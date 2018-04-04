**Category:** analysis

This function calculates the derivatives of a function according to the Gold method described in [(Deboeck, 2010)](https://doi.org/10.1080/00273171.2010.498294) including management of variable time steps.

# Inputs

**TimeSeries-** Is a vector containing the values of the function to be derivated. 

**time-** Is a vector containing time values.

**Embedding-** Is a scalar containing the number of points to consider for derivative calculation. Emedding must be greater than 2 because at least two points are needed for the calculation of the first derivatives and at least 3 for the calulation of the second derivative.

# Outputs

Returns a list containing the time values in which the derivative was calculated, the derivative values and the
number of points used for the derivative calculation ("Embedding" column), which is constant.
