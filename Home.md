Welcome to the remi wiki!
In this wiki you will be able to navigate through the different functions presented in the file functions.R and learn about their purpose, inputs and outputs needed.

In the file there are three types of functions:
- Auxiliary functions: these functions are used by the simulation functions to generate data but they can also be used by themselves. The auxiliary functions presented in the file are:
* damping
* convol2
* excitation_function3
* calculate_gold2

- Simulation: functions that allow the user to create data sets with certain characteristics. These can then be used by the analysis functions (described below) to verify how they fit "ideal" signals as a first step, before using them directly in real data sets. The simulation functions presented in the file are:
* DOREMI_generate_order1
* simulation_generate_order1

-Analysis:
* doremi_analyse_order1 