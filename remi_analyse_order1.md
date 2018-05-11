**Category:** analysis

The analysis performs the following multilevel regression:

![Multilevel regression as described by Mongin et al. (2018).](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_estimation.png)

with the index _j_ accounting for the different individuals, _i_ for the time, and ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_errorterm.png)  being the error term. ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_deriv.png) is the derivative calculated on ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_NE.png) points, and _y_ and _E_  are the signal and the excitation averaged on ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_NE.png)  points.
From this equation, the coefficients provided as outputs of the function are calculated as follows:
- Damping time: ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_damping_time.png) with ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_damping_rate.png)= ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_damping_rate2.png)
- Excitation coefficient: ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_exc_coefficient.png). It is the proportionality between the excitation and the maximum value reached by the variable experiencing this excitation.
- Equilibrium value: ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_eqvalue.png). it is the stable value reached in the absence of excitation.

The estimation is performed using the lmer function from the lme4 package in R. With the above estimated parameters, the estimated signal can be reconstructed for each individual by first performing the convolution of the excitation   with the Green function ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_green_fnc.png), having a damping rate ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_damping_rate.png) equal to the estimated and then offsetting the resulting signal with ![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_eqvalue2.png).

For more details, please see Mongin et al.(2018).

# Inputs

**UserData-** Is a data frame or data table containing at least two columns: one containing the identifier for each individual and the other one the signal to be analysed. 

**ID-** Is a STRING containing the NAME of the column of UserData containing the IDENTIFIER of the individual.If this parameter is not entered when calling the function, the function generates an error.

**Input-** Is a STRING containing the NAME of UserData column containing the EXCITATION vector. If this parameter is not entered when calling the function, the excitation is assumed to be constant/non existent. In this case, the multilevel regression is done but the excitation coefficient is not calculated nor the estimated signal.

**Time-** Is a STRING containing the NAME of the column of UserData containing the TIME vector. If this parameter is not entered when calling the function, it is assumed that time steps are of 1 unit and the time vector is generated internally in the function.

**signalcolumn-** Is a STRING containing the NAME of the column of UserData containing the SIGNAL vector to be studied. This parameter can't be left empty.

Parameters for the calculation of derivatives:

**Embedding-** Is a positive integer containing the number of points to be used for the calculation of the derivatives. Its value by default is 2 as at least two points are needed for the calculation of the first derivative.

# Outputs

Returns four objects:

**data-** A data.frame including the input data (for comparison purposes) and other intermediate calculations used to prepare the variables for the fit, more specifically:

Dampedsignal_rollmean - calculation of the moving average of the signal in _Embedding_ points. 

Dampedsignal_derivate1 - calculation of the first derivative of the signal according to the GOLD method in _Embedding_ points. 

timecol_derivate - calculation of the moving average of the time vector in _Embedding_ points.

excitation_rollmean - calculation of the moving average of the excitation vector in _Embedding_ points. 

Dampedsignal_estimated - estimated signal calculated as the convolution of the Green function and the excitation vector with an added offset (see above).


**resultID-** a data.frame including for each individual, listed by his/her ID number, the damping time, the excitation coefficient and the equilibrium value (see variables presented above).

**resultmean-** a data.frame including the average of the fixed effects of the three coefficients mentioned above for all the individiuals. 

**regression-** a list containing the summary of the multilevel regression and the random coefficients of the regression.


