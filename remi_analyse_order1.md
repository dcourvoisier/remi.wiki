**Category:** analysis

The analysis performs the following multilevel regression:

![Multilevel regression as described by Mongin et al. (2018).](https://raw.githubusercontent.com/dcourvoisier/remi/master/Eq_estimation.png)
# Inputs

**UserData-** Is a data frame or data table containing at least two columns: one containing the identifier for each individual and the other one the signal to be analysed. 

**ID-** Is a STRING containing the NAME of the column of UserData containing the IDENTIFIER of the individual.If this parameter is not entered when calling the function, the function generates an error.

**Input-** Is a STRING containing the NAME of UserData column containing the EXCITATION vector. If this parameter is not entered when calling the function, the excitation is assumed to be constant/non existent. The solution to the differential equation presented is a decreasing exponential in this case, multilevel regression is done but the signal is not generated. 

**Time-** Is a STRING containing the NAME of the column of UserData containing the TIME vector. If this parameter is not entered when calling the function, it is assumed that time steps are of 1 unit and the time vector is generated internally in the function.

**signalcolumn-** Is a STRING containing the NAME of the column of UserData containing the SIGNAL vector to be studied. This parameter can't be left empty.

Parameters for the calculation of derivatives:

**Embedding-** Is a positive integer containing the number of points to be used for the calculation of the derivatives. Its value by default is 2 as at least two points are needed for the calculation of the first derivative.

# Outputs

Returns for objects:

**data-** A data.frame including the input data (for comparison purposes) and other intermediate calculations used to prepare the variables for the fit, such as the calculation of derivatives, the calculation of rollmeans, behavior signal and finally, the generated estimated signal.

**resultID-** a data.frame including for each individual, listed by his/her ID number, the damping time, the excitation coefficient and the offset resulting from the regression.

**resultmean-** a data.frame including the average of the FIXED EFFECTS of the three coefficients mentioned above for all the individiuals. 

**regression-** a list containing the summary of the multilevel regression and the random coefficients of the regression.


