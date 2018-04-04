**Category:** simulation, analysis.

This function returns a vector containing the solution to the first order differential equation presented. That is, the convolution of the Green equation and the excitation function.
# Inputs

**dampingTime-** Signal damping coefficient. It indicates the "speed" with which the exponential function decreases. It should be a signed integer (dampingTime>0).

**inputvec-** Is a vector containing the values of the excitation signal in certain time points.  

# Outputs
Returns a vector containing the convolution of the Green function calculated through the damping time and the excitation vector, evaluated in the points of the excitation vector.
