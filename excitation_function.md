**Category:** simulation

This function generates an excitation signal formed by pulses with a certain amplitude and duration, randomnly distributed in a given time with a minimum spacing.
The package "seewave" already contains a function that generates a pulse (_pulsew_ function). The improvement of this function, regarding pulsew is that it is possible to generate pulses of different duration and amplitude, and not just unitary (amplitude=1) as it is the case of the _pulsew_ function.

# Inputs

**amplitude-** Is a scalar or a vector indicating the maximum value of the pulse. If it is a scalar, all the pulses will have the same amplitude. If it is a vector, its size must be the number of excitations, Nexc, as each pulse will have the amplitude found in the corresponding position of the amplitude vector.  

**Nexc-** Is a scalar indicating the number of pulses to be generated.

**duration-** Is a scalar or a vector of size Nexc, indicating the duration of the pulse. As for _amplitude_, if it is a scalar, all the pulses will have the same duration. Whereas if it is a vector, its size must be the number of excitations, Nexc.

**Npoints-** Is a scalar containing the maximum number of points in which the excitation function will be calculated.
 
**minspacing-** As pulses are generated randomnly, minspacing is a scalar that indicates minimum spacing between pulses, thus avoiding overlapping of the pulses in time.

# Outputs

Returns a list containing the values of the excitation function ("excitation") and the values of time generated ("excitationtimes").
Beware that the following condition should apply: 

![equation](http://www.sciweavers.org/upload/Tex2Img_1522829963/render.png)

Being ![equation](http://www.sciweavers.org/upload/Tex2Img_1522829993/render.png) the random time of "silent" of the pulse (in which the signal is 0). Otherwise a warning message will be generated.

