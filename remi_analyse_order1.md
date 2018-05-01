**Category:** analysis

Given a behavior signal and an excitation for each individual of a set, this function assumes that each behavior signal is a solution of the differential equation presented.
The function then does a multilevel regression to estimate the damping time (coefficient of the behavior signal), the coefficient of the excitation and the offset for each individual.
With these coefficients and with the excitation function, the function estimates the theoretical behavior signal.

The function also provides the regression summary and statistical parameters about the quality of the fit.

# Inputs

**UserData-** Is a data frame or data table containing at least two columns: one containing the identifier for each individual and the other one the signal to be analysed. 

**ID-** Is a STRING containing the NAME of the column of UserData containing the IDENTIFIER of the individual.If this parameter is not entered when calling the function, the function generates an error.

**Input-** Is a STRING containing the NAME of UserData containing the EXCITATION.If this parameter is not entered when calling the function, the excitation is assumed to be constant/non existent. The solution to the differential equation presented is a decreasing exponential in this case, multilevel regression is done but the signal is not generated. 

**Time-** Is a STRING containing the NAME of the column of UserData containing the TIME.If this parameter is not entered when calling the function, it is assumed that time steps are of 1 unit and the time vector is generated internally in the function.

**signalcolumn-** Is a STRING containing the NAME of the column of UserData containing the SIGNAL to be studied.This parameter can't be left empty.

Parameters for the calculation of derivatives:

**Embedding-** Is a positive integer containing the number of points to be used for the calculation of the derivatives.Its value by default is 2 as at least two points are needed for the calculation of the first derivative.

# Outputs

Returns three tables:

**data-** includes the input data (for comparison purposes) and other intermediate calculations used to prepare the variables for the fit, such as the calculation of derivatives, the calculation of rollmeans, behavior signal and finally, the generated estimated signal.

**resultID-** includes, for each individual, listed by his/her ID number, the damping time, the excitation coefficient and the offset resulting from the regression.

**resultmean-** includes the average of the FIXED EFFECTS of the three coefficients mentioned above for all the individiuals. Beware that the excitation coefficient and offset are divided by the damping time.

And information on the multilevel regression used:

Parameter summaries (fixed and random effects) and model fit statistics. The summaries are extracted with the S3 function "summary()".


