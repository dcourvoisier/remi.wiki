**Category:** simulation

This function generates an excitation signal formed by pulses with a certain amplitude and duration, randomnly distributed in a given time with a minimum spacing.
The package "seewave" already contains a function that generates a pulse (_pulsew_ function). The improvement of this function, regarding pulsew is that it is possible to generate pulses of different duration and amplitude, and not just unitary (amplitude=1) as it is the case of the _pulsew_ function.

# Inputs

**amplitude-** Is a scalar indicating the maximum value of the pulse. Must be greater than 0 otherwise an error is generated.

**Nexc-** Is a scalar indicating the number of pulses to be generated. Must be greater than 0 otherwise an error is generated.

**duration-** Is a scalar indicating the duration of the pulse. Must be greater than 0 otherwise an error is generated.

**Npoints-** Is a scalar containing the maximum number of points in which the excitation function will be calculated.
 
**minspacing-** As pulses are generated randomnly, minspacing is a scalar that indicates minimum spacing between pulses, thus avoiding overlapping of the pulses in time.

# Outputs

Returns a list containing the values of the excitation function ("excitation") and the values of time generated ("excitationtimes").

