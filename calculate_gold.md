**Category:** analysis

This function calculates the derivatives of a function according to the GOLD method described in [(Deboeck, 2010)](https://doi.org/10.1080/00273171.2010.498294). 

# Inputs

**TimeSeries-** Is a vector containing the values of the function to be derivated. 

**time-** Is a vector containing time values. It has the same length as TimeSeries.

**Embedding-** Is a signed integer indicating the number of points to consider for derivative calculation. Emedding must be greater than 2 because at least two points are needed for the calculation of the first derivatives and at least 3 for the calulation of the second derivative.

# Outputs

Returns a list containing three columns:
**dtime-** the time values in which the derivative was calculated. That is, the roll mean of the input "time" vector in "Embedding" points.
**dsignal-** the calculated derivative of the "TimeSeries" vector according to the GOLD method, considering "Embedding" points.
**Embedding-** number of points used for the derivative calculation ("Embedding" column), which is constant.
