**Category:** simulation, analysis.

The model assumes that the signal to be studied is a solution to the first order linear differential equation with constant coefficients of the form: 

![equation](http://www.sciweavers.org/upload/Tex2Img_1522826965/render.png) (1)

The Green function is the solution to the first order linear differential equation of the form: 

![equation](http://www.sciweavers.org/upload/Tex2Img_1522827026/render.png) (2)

That is the general differential equation in which the excitation term E(t) has been replaced by a Dirac delta function 
![equation](http://www.sciweavers.org/upload/Tex2Img_1522826711/render.png). The Green function is thus the answer of the system to a single excitation. The solution has the form:

![equation](http://www.sciweavers.org/upload/Tex2Img_1522826838/render.png) (3)

And with this result, it is possible to calculate the solution to the general differencial equation as:

![equation](http://www.sciweavers.org/upload/Tex2Img_1522828521/render.png) (4)

  

# Inputs

**Npoints -** Number of time points in which the function will be evaluated. It should be an integer. 

**dampingTime -** Signal damping coefficient. It indicates the "speed" with which the exponential function decreases. It should be a signed integer (dampingTime>0).

# Outputs

The output is a vector containing the function G(t) values as defined in (3) in the number of points given in Npoints. The time vector is created internally assuming 1 unit steps but not returned.
