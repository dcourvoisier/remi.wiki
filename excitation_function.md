**Category:** simulation

This function generates a random sequence of squared pulses with a certain amplitude, duration, and minimum spacing.
The package "seewave" already contains a function that generates a pulse (_pulsew_ function). The improvement of this function, regarding pulsew is that it is possible to generate pulses of different duration and amplitude, and not just unitary (amplitude=1) as it is the case of the _pulsew_ function.

# Inputs

**amplitude-** Is a scalar indicating the amplitude of the pulse. Must be greater than 0 otherwise an error is generated.

**Nexc-** Is an integer indicating the number of pulses to be generated. Must be greater than 0 otherwise an error is generated.

**duration-** Is a scalar indicating the duration of the pulse. Must be greater than 0 otherwise an error is generated.

**Nf-** is an integer indicating the number of points of the output vector
 
**minspacing-** As pulses are generated randomnly, minspacing is a scalar that indicates minimum spacing between pulses, thus avoiding overlapping of the pulses in time.

# Outputs

Returns a list of two objects:

**excitation-** vector containing the values of the excitation function 

**excitationtimes-** vector of the values of time generated 

