**Category:** simulation, analysis.

Convol2 returns a vector containing the convolution of two functions. In the file it is used to calculate the convolution of the Green solution and the excitation function in order to find the solution to the general linear first order differential equation.

The R stats package already contains a function that does the convolution of two functions.
This function however was causing a shift in the values when calculating the derivatives in the differential 
equations in which this function is used in the file.
The shifting came from the fact that the excitation signal switches from 0 to a certain value "E" in a certain time.
Convolve function uses the fast fourier transform to calculate the convolution and the latter considers value "E" at the switching point (considers value "to the right").
Convol2 considers the value to be 0 at the switching point (considers value "to the left") so as to match the procedure with which the derivatives are calculated .

In order to do this, convol2 implements the following equation through a **for** loop:

![equation](http://www.sciweavers.org/upload/Tex2Img_1522827893/render.png)

# Inputs

**f1-** Is a vector containing the values of the first function evaluated in certain time points  
**f2-** Is a vector containing the values of the second function evaluated in the **same** time points  
# Outputs

Returns a vector containing the convolution of the two functions.

