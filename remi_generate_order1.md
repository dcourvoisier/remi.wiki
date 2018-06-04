**Category:** simulation, analysis.

This function performs the convolution between the Green function of the differential equation (1) and an excitation vector. It returns a list containing a vector with the values of the solution to equation (1) for a given excitation vector and a damping time and a vector containing the time values.

# Inputs

**dampingTime-** Signal damping time. It is the inverse of γ in equation (1). It represents the characteristic response time of the solution of the differential equation. 

**inputvec-** Is a vector containing the values of the excitation signal.

**inputtim-** Is a vector containing the values of time for the excitation signal.

# Outputs

Returns a list containing: 

**y-** vector of same length as inputvec containing the convolution of the Green function for the given damping time and excitation vector.

**t-** vector containing the time values