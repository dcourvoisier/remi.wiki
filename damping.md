**Category:** simulation, analysis

The Green function is the solution to the first order linear differential equation of the form: 

\deqn{\frac{dG(t)}{dt} - \gamma G(t) = E(t)} 

in which the excitation term E(t) of the equation is replaced by a Dirac delta function \eqn{\delta(t)}. It is thus the answer of the system to a single excitation. 
The solution to the general differencial equation will be:

\deqn{S(t) = \int {E(t')G(t-t')dt'}}

And the Green function coded in the _damping_ function is the following:

\deqn{G(t) =\frac{1}{1 + \frac{1}{2 \tau}} exp(\frac{-t}{\tau})}   

# Inputs

**Npoints -** Number of time points in which the function will be evaluated. It should be an integer. 

**dampingTime -** Signal damping coefficient. It indicates the "speed" with which the exponential function decreases. It should be a signed integer (dampingTime>0).

# Outputs

The output is a vector containing the function G(t) values in the number of points given in Npoints. The time vector is created internally assuming 1 unit steps but not returned.
