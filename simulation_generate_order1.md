**Category:** simulation

Simulation of various individual signals with intra and inter noise.
Generates signals corresponding to the solution of the differential equation presented, modelling the response of an individual to an excitation signal for different individuals with different damping times by adding extra and inter noise.

# Inputs

**Nindividuals-** Is a positive integer indicating the number of signals that will be simulated, each of them corresponding to an individual.

**dampingTime-** Signal damping coefficient. It indicates the "speed" with which the exponential function decreases. It should be a signed integer (dampingTime>0).

Same parameters used as input for the _excitation_function_ function (see _excitation_function_for more details).

**amplitude-** Is a scalar indicating the value of the excitation pulse. Must be greater than 0 otherwise an error is generated.

**Nexc-** Is a scalar indicating the number of pulses to be generated.Must be greater than 0 otherwise an error is generated.

**duration-** Is a scalar indicating the duration of the pulse. Must be greater than 0 otherwise an error is generated.

**Npoints-** Is a scalar containing the maximum number of points in which the excitation function will be calculated.
 
**minspacing-** As pulses are generated randomnly, minspacing is a scalar that indicates minimum spacing between pulses, thus avoiding overlapping of the pulses in time.

Addition of noise to the signal:

**interNoise-** Is the noise added to the dampingTime accross individuals to simulate individual resiliance to return back to equilibrium. It follows a normal distribution.

**intraNoise-** It is the noise added in each individual signal. It also follows a normal distribution. The final noise added to the signal is this parameter times the maximum amplitude of the convolution when using an excitation containing a single pulse (normalisation).

# Outputs

Returns a table containing the individual ID, and for each ID the time values, the signal generated (raw, no noise) the signal with noise and the excitation.