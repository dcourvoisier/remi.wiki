**Category:** simulation

This function generates sampled solutions of the differential equation for a set of individuals and a random excitation, including intra and inter noise for several individuals.

In order to do this, the function generates a pseudocontinuous signal per individual that is a solution to equation (1). The number of points of this signal is calculated with the inputs "precision" and "Nf". From this expanded signal, the function samples points with a constant time step in order to have the number of points indicated in Nf.
These operations are repeated as many times as the value set in the input "Nindividuals".
Once the signal is sampled, intra and internoise with normal distributions are added.

# Inputs

**Nindividuals-** Is a positive integer indicating the number of signals that will be simulated, each of them corresponding to an individual.

**dampingTime-** Signal damping time. It is the characteristic response time of the solution to equation (1), and corresponds to the time needed to reach 37% of the maximum value when there is no excitation (or 63% of the maximum value for a constant excitation). It should be a signed integer (dampingTime>0).

Same parameters used as input for the excitation function (see [excitation_function](https://github.com/dcourvoisier/remi/wiki/excitation_function) for more details).

**amplitude-** is a signed integer or vector of signed integers indicating the amplitude of the pulse. It must be greater than 0, otherwise an error is generated. It should also have as many elements as the number of pulses (Nexc). If this is not the case and the elements are less than the number of pulses, the amplitude vector will be "recycled" and the elements from it will be repeated until all the pulses are covered (for instance, if the signal has 6 pulses and the amplitude vector has two elements, pulses 1,3 and 5 will have the same amplitude as the first element of the amplitude vector and pulses 2,4 and 6 that of the second element). A warning will also be generated. 

**Nexc-** is a signed integer indicating the number of pulses to be generated. It must be greater than 0, otherwise an error is generated.

**duration-** is a signed integer or vector of signed integers indicating the duration of the pulse in time units. It must be greater than 0, otherwise an error is generated. As for the amplitude, it should also have as many elements as the number of pulses (Nexc). If this is not the case and the elements are less than the number of pulses, the amplitude vector will be "recycled" and the elements from it will be repeated until all the pulses are covered.A warning will also be generated. 

**Nf-** is a signed integer indicating the number of points of the output vector.

**tmax-** is a signed integer indicating the maximum time range of the excitation in time units. The time vector generated will go from 0 to tmax.
 
**minspacing-** as pulses are generated randomnly, minspacing is a signed integer that indicates minimum spacing between pulses, thus avoiding overlapping of the pulses in time. It can be 0 indicating that pulses can follow one another.

**precision-** is a signed integer indicating the number of intermediate points that will be considered for the generation of the excitation signal (that will be Nf*precision). It must be greater than 1.


Addition of noise to the signal:

**interNoise-** Is the inter-individual noise added. The dampingTime accross individuals follows a normal distribution centered on the input parameter dampingTime with a standard deviation of interNoise*dampingTime

**intraNoise-** It is the noise added in each individual signal. It also follows a normal distribution with a standard deviation equal to this parameter times the maximum amplitude of the convolution when using an excitation containing a single pulse (normalisation).

# Outputs

Returns a list of two tables containing the following columns:

**ID -** individual identifier (starting by 1 and increasing by 1).

**excitation -** excitation signal generate through the excitation_function

**timecol -**  time values

**Dampedsignalraw -** signal with no noise (inter noise added for each individual)

**Dampedsignal -** signal with intra noise added


The first table is called _rawdata_ and it contains all of the values calculated to generate a pseudo-continuous function according to Nf and precision introduced (it contains Nf*precision lines).

The second table is called _data_ and it contains the values sampled from the first table with constant time steps (it contains Nf lines).
