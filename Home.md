Welcome to the remi_smmr wiki!
In this wiki you will be able to navigate through the different functions presented in the file _remi_smmr.R_ and learn about their purpose, inputs and outputs. The functions are briefly presented below by hierarchy (from the least important to the most important). More details on each function can be found in the different pages of this wiki, named after the name of the function.

# Introduction
The interest of the model is to be able to predict trends in real data sets (through its analysis function, see below) that might behave as a solution to equation 

 Y'(t) = -gamma*Y(t) + E(t)  (1)

where Y(t) is the data analyzed, Y'(t) is its first derivative, and E(t) is the excitation term creating the dynamics of Y(t). To do so, it performs a multilevel regression on the input data using the first derivative calculated by the GOLD method (ref), and outputs the coefficients of interest that are the excitation coefficient, the damping time τ and the equilibrium value (see analyse function for more detail ** put a link here**). 

Function
Solution of equation 1 for Y(0)=0 can be writen as: 

y(t) = Integral{E(t')G(t-t')dt'} (2)

and can be generated for simulation purpose.

According to this, in the file there are three types of functions:
### Auxiliary functions
These functions are used by the simulation functions to generate data but they can also be used independently. They are for the most part of them, functions that carry out some mathematical operation with data. The auxiliary functions presented in the file are:
* **excitation_function:** generates a random succession of squared pulses for a given number of points, number of pulses, amplitude and duration (used for simulation puroses only).
* **calculate_gold:** calculates the derivative of a group of data points by using the GOLD method (ref)

### Simulation
These are functions that allow the user to create data that are solution of equation (1). The simulation functions presented in the file are:
* **remi_generate_order1:** Creates the solution of of equation 1 for a given damping time and excitation vector.
* **simulation_generate_order1:** creates a set of signals solution of equation (1) for a random excitation. Number of points, damping time, intra-individual noise and inter-individual noise can be controlled.

### Analysis
The analysis function presented in the file is:
* **remi_analyse_order1**: the function performs a multilevel regression of equation (1) and provide the calculated derivatives, the fixed and random coefficient as well as the estimated signals.