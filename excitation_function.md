**Category:** simulation

This function generates a random sequence of squared pulses with a certain amplitude, duration, and minimum spacing.
The package "seewave" already contains a function that generates a pulse (_pulsew_ function). The enhancement of this function, regarding _pulsew_ is that it is possible to generate pulses of different duration and amplitude, and not just unitary (amplitude=1).

# Inputs

**amplitude-** is a signed integer or vector of signed integers indicating the amplitude of the pulse. It must be greater than 0, otherwise an error is generated. It should also have as many elements as the number of pulses (Nexc). If this is not the case and the elements are less than the number of pulses, the amplitude vector will be "recycled" and the elements from it will be repeated until all the pulses are covered (for instance, if the signal has 6 pulses and the amplitude vector has two elements, pulses 1,3 and 5 will have the same amplitude as the first element of the amplitude vector and pulses 2,4 and 6 that of the second element).A warning will also be generated. 

**Nexc-** is a signed integer indicating the number of pulses to be generated. It must be greater than 0, otherwise an error is generated.

**duration-** is a signed integer or vector of signed integers indicating the duration of the pulse in time units. It must be greater than 0, otherwise an error is generated. As for the amplitude, it should also have as many elements as the number of pulses (Nexc). If this is not the case and the elements are less than the number of pulses, the amplitude vector will be "recycled" and the elements from it will be repeated until all the pulses are covered.A warning will also be generated. 

**Nf-** is a signed integer indicating the number of points of the output vector.

**tmax-** is a signed integer indicating the maximum time range of the excitation in time units. The time vector generated will go from 0 to tmax.
 
**minspacing-** as pulses are generated randomnly, minspacing is a signed integer that indicates minimum spacing between pulses, thus avoiding overlapping of the pulses in time. It can be 0 indicating that pulses can follow one another.

**precision-** is a signed integer indicating the number of intermediate points that will be considered for the generation of the excitation signal (that will be Nf*precision). It must be greater than 1.

# Outputs

Returns a list of two objects:

**E-** vector containing the values of the excitation function generated. 

**t-** vector containing the values of time generated 

