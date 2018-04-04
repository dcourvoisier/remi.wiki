**Category:** simulation

Simulation of various individual signals with intra and inter noise.
Generates signals corresponding to the solution of the differential equation presented, modelling the response of an individual to an excitation signal for different individuals with different damping times by adding extra and inter noise.

# Inputs

**Nindividuals-** Is a positive integer indicating the number of signals that will be simulated, each of them corresponding to an individual.

Same parameters used as input for the _damping_ function (see _damping_ for more details). 

**dampingTime-** Signal damping coefficient. It indicates the "speed" with which the exponential function decreases. It should be a signed integer (dampingTime>0).

Same parameters used as input for the _excitation_function3_ function (see _excitation_function3_for more details).

**amplitude-** Is a scalar or a vector indicating the value of the excitation pulse. If it is a scalar, all the pulses will have the same amplitude. If it is a vector, its size must be the number of excitations, Nexc, as each pulse will have the amplitude found in the corresponding position of the amplitude vector.  

**Nexc-** Is a scalar indicating the number of pulses to be generated.

**duration-** Is a scalar or a vector of size Nexc, indicating the duration of the pulse. If it is a scalar, all the pulses will have the same duration. If it is a vector, its size must be the number of excitations, Nexc, as each pulse will have the duration found in the corresponding position of the duration vector.

**Npoints-** Is a scalar containing the maximum number of points in which the excitation function will be calculated.
 
**minspacing-** As pulses are generated randomnly, minspacing is a scalar that indicates minimum spacing between pulses, thus avoiding overlapping of the pulses in time.

Addition of noise to the signal:

**interNoise-** Is the noise added to the dampingTime accross individuals to simulate individual resiliance to go bac to equilibrium. It follows a normal distribution.

**intraNoise-** It is the noise added in each individual signal. It also follows a normal distribution.

# Outputs

Returns a list containing the time values in which the derivative was calculated, the derivative values and the number of points use for the derivative calculation ("Embedding" column), which is constant.