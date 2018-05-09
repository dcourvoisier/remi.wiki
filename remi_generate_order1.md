**Category:** simulation, analysis.

This function returns a vector containing the solution to the first order differential equation presented for a given excitation vector and damping time.
# Inputs

**dampingTime-** Signal damping time. It is the inverse of gamma in equation (1) and represent the characteristic response time of the solution of the differential equation. 

**inputvec-** Is a vector containing the values of the excitation signal.

# Outputs
Returns a vector of same length as inputvec containing the convolution of the Green function for the given the damping time and the excitation vector.
