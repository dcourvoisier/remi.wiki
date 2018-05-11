**Category:** simulation, analysis.

This function performs the convolution between the Green function of the differential equation (1) and an excitation vector. It returns a vector containing the solution to equation (1) for a given excitation vector and a damping time.

# Inputs

**dampingTime-** Signal damping time. It is the inverse of gamma in equation (1). It represents the characteristic response time of the solution of the differential equation. 

**inputvec-** Is a vector containing the values of the excitation signal.

# Outputs
Returns a vector of same length as inputvec containing the convolution of the Green function for the given damping time and excitation vector.
