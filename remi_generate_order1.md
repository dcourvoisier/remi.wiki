**Category:** simulation, analysis.

This function returns a vector containing the solution to the first order differential equation presented. That is, the convolution of the Green equation and the excitation function.
# Inputs

**dampingTime-** Signal damping coefficient. It indicates the "speed" with which the exponential function decreases. It should be a signed integer (dampingTime>0).

**inputvec-** Is a vector containing the values of the excitation signal in certain time points.  

**convmethod-** Is a boolean that indicates the convolution method. If set to 0, the convolution will be done to the left, that is, picking the values of the excitation before it changes value. If set to 1, the convolution will be done to the right by using the basic library function "convolve" that uses the point to the right, that is, when the excitation has changed value. If parameter convmethod is not specified, it is set to 0 (convolution to the left).    

# Outputs
Returns a vector containing the convolution of the Green function calculated through the damping time and the excitation vector, evaluated in the points of the excitation vector.
