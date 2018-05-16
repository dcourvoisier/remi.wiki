Welcome to the remi_smmr wiki!
In this wiki you will be able to navigate through the different functions presented in the file _remi_smmr.R_ and learn about their purpose, inputs and outputs. The functions are briefly presented below by hierarchy (from the least important to the most important). More details on each function can be found in the different pages of this wiki, named after the name of the function.

# Introduction
The interest of the model is to be able to predict trends in real data sets (through its analysis function, see below) that might behave as a solution to equation: 

![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_general.png)     (1) 

where:

Y(t) is the data analyzed

Y'(t) is its first derivative 

E(t) is the excitation term creating the dynamics of Y(t)

γ is the damping rate, the inverse of which is the damping time. The damping rate indicates the relative variation of the signal with respect to time when the excitation term is 0.
The damping time is the characteristic response time of the solution to equation (1), and corresponds to the time needed to reach 37% of the maximum value when there is no excitation (or 63% of the maximum value for a constant excitation).

The model performs a multilevel regression on the input data using the first derivative calculated by the Gold method [(Deboeck, 2010)](https://doi.org/10.1080/00273171.2010.498294), and outputs the coefficients of interest that are the excitation coefficient, the damping time τ and the equilibrium value (see the [analysis function](https://github.com/dcourvoisier/remi/wiki/remi_analyse_order1) for more details). 

The solution of equation (1) for Y(0)=0 can be writen as: 

![](https://raw.githubusercontent.com/dcourvoisier/remi/master/equations/Eq_solution.png)     (2) 

and can be generated for simulation purposes and as part of the analysis function (estimated signal).

According to this, in the file there are three types of functions:
### Auxiliary functions
These functions are used by the simulation and/or analysis functions but they can also be used independently. They are for the most part of them, functions that carry out some mathematical operation with data. The auxiliary functions presented in the file are:
* **excitation_function:** generates a random succession of squared pulses for a given number of points, number of pulses, amplitude and duration (used for simulation purposes only).
* **calculate_gold:** calculates the derivative of a group of data points by using the Gold method [(Deboeck, 2010)](https://doi.org/10.1080/00273171.2010.498294)

### Simulation
These are functions that allow the user to create data that are solution of equation (1). The simulation functions presented in the file are:
* **remi_generate_order1:** Creates the solution of equation (1) for a given damping time and excitation vector.
* **simulation_generate_order1:** creates a set of signals solution of equation (1) for a random excitation. Number of points, damping time, intra-individual noise and inter-individual noise can be controlled.

### Analysis
The analysis function presented in the file is:
* **remi_analyse_order1**: the function performs a multilevel regression of equation (1) and provides the calculated derivatives, the fixed and random coefficients and the estimated signals.