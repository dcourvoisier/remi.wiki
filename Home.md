Welcome to the remi_smmr wiki!
In this wiki you will be able to navigate through the different functions presented in the file _remi_smmr.R_ and learn about their purpose, inputs and outputs. The functions are briefly presented below by hierarchy (from the least important to the most important). More details on each function can be found in the different pages of this wiki, named after the name of the function.

# Introduction
The analytical model  implemented in the code presented assumes that the signal to be studied is a solution to the first order linear differential equation with constant coefficients of the form:
 y'(t) = -gamma*y(t) + E(t)  (1)

<mml:math xmlns:mml="http://www.w3.org/1998/Math/MathML" xmlns:m="http://schemas.openxmlformats.org/officeDocument/2006/math"><mml:mover accent="true"><mml:mrow><mml:mi mathvariant="normal">Y</mml:mi></mml:mrow><mml:mo>˙</mml:mo></mml:mover><mml:mfenced separators="|"><mml:mrow><mml:mi mathvariant="normal">t</mml:mi></mml:mrow></mml:mfenced><mml:mo>+</mml:mo><mml:mi mathvariant="normal">γ</mml:mi><mml:mi mathvariant="normal">Y</mml:mi><mml:mfenced separators="|"><mml:mrow><mml:mi mathvariant="normal">t</mml:mi></mml:mrow></mml:mfenced><mml:mo>=</mml:mo><mml:mi mathvariant="normal">E</mml:mi><mml:mfenced separators="|"><mml:mrow><mml:mi mathvariant="normal">t</mml:mi></mml:mrow></mml:mfenced></mml:math>

The solution to this equation is:

y(t) = Integral{E(t')G(t-t')dt'} (2)

In which y(t) is the signal, y'(t) is the derivative of the signal, G(t) is the Green function and E(t) is the excitation term.

The model uses equation (2) to simulate data that is thus solution to equation (1) and then analyse this data through the calculation of derivates and a multilevel regression applied to (1) to find the coefficients for the signal, the excitation term and offset. With this information the model recreates the signal. As noise can be added, the user can easily verify that the analysis function recreates the signal even if the level of noise is very high.

The interest of the model is to be able to predict trends in real data sets (through its analysis function, see below) that might behave as a solution to equation (1). 

According to this, in the file there are three types of functions:
### Auxiliary functions
These functions are used by the simulation functions to generate data but they can also be used independently. They are for the most part of them, functions that carry out some mathematical operation with data. The auxiliary functions presented in the file are:
* **excitation_function:** generates the excitation signal given a number of points, the number of pulses to create, their amplitude and duration, distributed randonmly in time (used for simulation puroses only).
* **calculate_gold:** calculates the derivative of a group of data points by using the gold method, to reduce error (used for analysis only).

### Simulation
These are functions that allow the user to create data sets with certain characteristics. These can then be used by the analysis functions (described below) to verify how they fit "ideal" signals at a first step, before using them directly in real data sets. The simulation functions presented in the file are:
* **remi_generate_order1:** creates a signal following an increase while excitation is greater than 0 and then an exponential decrease, given a number of data points and a damping time.
* **simulation_generate_order1:** creates a table containing time values and simulated signal values for a set of inviduals. A signal without noise is generated but noise can be added between individuals and in each individual signal through two parameters, in order to simulate variation of behavior between individuals.

### Analysis
These are the core of the file, as they allow to study and extract conclusions of real data sets. The analysis function presented in the file is:
* **remi_analyse_order1**: assuming that the signal is a solution to a linear first order differential equation with constant coefficients, this function allows to extract data from a table by providing as input the name of the columns, to calculate the derivatives of the signal -based on the data- and then to carry out a multilevel regression in order to find the coefficients for the signal, excitation and offset. The function provides with the intermediate calculations (calculation of derivatives, for instance) and the coefficients found for each individual. The statistical values to evaluate the quality of the fit (standard errors, t values, regression summary) and the recreation of the signal with the coefficients obtained are also provided.