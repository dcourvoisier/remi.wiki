**Category:** analysis

Given a behavior signal and an excitation for each individual of a set, this function assumes that each behavior signal is a solution of the differential equation presented.
The function then does a multilevel regression to estimate the damping time (coefficient of the behavior signal), the coefficient of the excitation and the intercept for each individual.
With these coefficients and with the excitation function, the function estimates the theoretical behavior signal.

The function also provides the regression summary and statistical parameters about the quality of the fit.

# Inputs

**UserData-** Is a data frame or data table containing at least two columns: one containing the identifier for each individual and the other one the signal to be analysed. 

**ID-** Is a STRING containing the NAME of the column of UserData containing the IDENTIFIER of the individual.If this parameter is not entered when calling the function, a single individual is assumed and a linear regression is done instead.

**Input-** Is a STRING containing the NAME of UserData containing the EXCITATION.If this parameter is not entered when calling the function, the excitation is assumed to be constant/non existent. The solution to the differential equation presented is a decreasing exponential in this case, the amplitude of which is calculated in a second fit. 

**Time-** Is a STRING containing the NAME of the column of UserData containing the TIME.If this parameteris not entered when calling the function, it is assumed that time steps are of 1 unit and the time vector is generated internally in the function.

**signalcolumn-** Is a STRING containing the NAME of the column of UserData containing the SIGNAL to be studied.This parameter can't be left empty.

Parameters for the calculation of derivatives:

**EmbeddingNumber-** Is a positive integer containing the number of points to be used for the calculation of the derivatives.Its value by default is 2 as at least two points are needed for the calculation of the first derivative.

Notation parameters (optional):

**expnumber-** Is the experiment number, an optional parameter to mark data in the third table provided as output (see below).It can be left by default.

Parameters for the calculation of the estimated signal:

**convmethod-** Is a boolean that indicates the convolution method. If set to 0, the convolution will be done to the left, that is, picking the values of the excitation before it changes value. If set to 1, the convolution will be done to the right by using the basic library function "convolve" that uses the point to the right, that is, when the excitation has changed value. If parameter convmethod is not specified, it is set to 0 (convolution to the left).  

# Outputs

Returns three tables:

**data-** includes the input data (for comparison purposes) and other intermediate calculations used to prepare the variables for the fit, such as the calculation of derivatives, the calculation of rollmeans, behavior signal with and without noise when doing simmulations and finally, the generated estimated signal.

**resultID-** includes, for each individual, listed by his/her ID number, the behavior signal coefficient, the excitation coefficient and the intercept resulting from the regression.

**resultmean-** includes the experiment number and the average of the three coefficients mentioned above for all the individiuals.

And information on the multilevel regression used:

Parameter summaries (fixed and random effects) and model fit statistics. The summaries are extracted with the S3 function "summary()".


