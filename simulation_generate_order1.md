**Category:** simulation

Generation of various various sampled solution of equation (1) with intra and inter noise.
First continuous, then sampled, then noise

# Inputs

**Nindividuals-** Is a positive integer indicating the number of signals that will be simulated, each of them corresponding to an individual.

**dampingTime-** Signal damping time. It is the characteristic response time of the solution to equation (1), and corresponds to the time needed to reach 37% of the maximum value when there is no excitation (or 63% of the maximum value for a constant excitation). It should be a signed integer (dampingTime>0).

Same parameters used as input for the _excitation_function_ function (see _excitation_function_for more details).

**amplitude-** Is a scalar indicating the value of the excitation pulse. Must be greater than 0 otherwise an error is generated.

**Nexc-** Is a scalar indicating the number of pulses to be generated.Must be greater than 0 otherwise an error is generated.

**duration-** Is a scalar indicating the duration of the pulse. Must be greater than 0 otherwise an error is generated.

**Nf-** Is a scalar containing the maximum number of points in which the excitation function will be calculated.

**tmax-** Is a scalar indicating the time period in which the excitation and the generated signal will be calculated. It can be in seconds or any time unit.
 
**minspacing-** As pulses are generated randomnly, minspacing is a scalar that indicates minimum spacing between pulses, thus avoiding overlapping of the pulses in time.

**precision-** Is a scalar so that the pseudo continuous function generated (that will then be sampled) will have Nf*precision points. The purpose of this being to increase the precision with which the convolution is made (and thus the estimated signal) by giving a large number of points.

Addition of noise to the signal:

**interNoise-** Is the inter-individual noise added. The dampingTime accross individuals follows a normal distribution centered on the input parameter dampingTime with a standard deviation of interNoise*dampingTime

**intraNoise-** It is the noise added in each individual signal. It also follows a normal distribution with a standard deviation equal to this parameter times the maximum amplitude of the convolution when using an excitation containing a single pulse (normalisation).

# Outputs

Returns two table containing the individual ID, and for each ID the time values, the signal with no noise, the signal with noise and the excitation.
The first table is called rawdata and it contains all of the values calculated to generate a pseudo-continuous function according to Nf and precision introduced (it contains Nf*precision lines).

The second table is called data and it contains the values sampled with constant timme steps (it contains Nf lines).
