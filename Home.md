# Introduction

This library is a C port of the implementation of the method for computing the moment functions of Bingham distribution described in the referenced paper.

The density function of the Bingham distribution is given by

![the density function of the Bingham distribution](https://lh5.googleusercontent.com/5qj6TNwtccdSXggxYukn_yeTFHM5ekYLHEBHMWzqQZZVmtqJ0eo_wzgSgG9h5x4PBBqARTJMpzDC4mg=w1600-h678)

This library provides a fast way to calculate its moment function

![moment function](https://lh5.googleusercontent.com/g61e6p-De1asTPc_te9TxY7UlekwSBKbRD-JwF0rr3QNNz3bGI_pomjnLB306PUQtMIE9WmGv6g-0GQ=w1600-h678)

up to 4th order.
The calculation is done by piecewise rational approximation, where interpolation and Gaussian integrals are utilized. It is shown by numerical test that an accuracy of 5e−8 is attained remarkably faster than direct numerical quadrature.

The library provides several features:
* **Cross platform**. The source code can be compiled on Microsoft Visual Studio, GNU C Compiler (gcc), etc.

# Reference

(reference of the paper)

# How to use

## compiling

Save the files in a fresh subdirectory on your system. Type

`gcc sample.c`

## Sample code

	#include <stdlib.h>
	#include <stdio.h>
	#include <conio.h>
	#include <math.h>
	#include "bingham.h"

	int main(int argc, char** argv)
	{
		/* Input array */
		double b[3];
		/* Result structure */
		Moments M;
		
		/* Initialize the data structure and read the interpolation data. */
		binghamDataSpace* binghamDataPointer= initiateBingham();
		
		/* Calculation */
		int i;
		for(i=0;i<3;i++){
			b[0]= (rand()/(double)(RAND_MAX));
			b[1]= (rand()/(double)(RAND_MAX));
			b[2]= (rand()/(double)(RAND_MAX));
			
			M = bingham(b, binghamDataPointer);
		
			printf("Z:\t\t%.10e\nZ(x1^2):\t%.10e\nZ(x2^2):\t%.10e\n<x1^2>:\t\t%.10e\n<x2^2>:\t\t%.10e\n<x1^2*x2^2>:\t%.10e\n<x1^4>:\t\t%.10e\n<x2^4>:\t\t%.10e\n\n", M.Z, M.Z_x12, M.Z_x22, M.Q_x12, M.Q_x22, M.Q_x12x22, M.Q_x14, M.Q_x24);
		}
		
		/* Destroy the data structure and free the heap memory. */
		binghamDataFree(binghamDataPointer);

		return 0;
	}

# Documentation

## Data Structures

### Constants

> Divide

the dividing number, which is denoted as d in the referenced paper

> InterpNodesNumAxis_2D_Z

total number of 2D interpolation nodes along x(and y) axis, in calculating Z, Z(x1^2) and Z(x2^2)

> InterpNodesNumAxis_2D_Q

total number of 2D interpolation nodes along x(and y) axis, in calculating \<x1^2\>, \<x2^2\>, \<x1^2*x2^2\>, \<x1^4\> and \<x2^4\>

> AreaSpacing_Z

grid size for 2D interpolation, in calculating Z, Z(x1^2) and Z(x2^2)

> AreaSpacingHalf_Z

half of AreaSpacing_Z, defined to avoid repeated calculations

> AreaSpacingSquare_Z

square of AreaSpacing_Z, defined to avoid repeated calculations

> AreaSpacing_Q

grid size for 2D interpolation, in calculating \<x1^2\>, \<x2^2\>, \<x1^2*x2^2\>, \<x1^4\> and \<x2^4\>

> AreaSpacingHalf_Q

half of AreaSpacing_Q, defined to avoid repeated calculations

> AreaSpacingSquare_Q

square of AreaSpacing_Q, defined to avoid repeated calculations

> InterpNodesNumAxis_1D

total number of 1D interpolation nodes, in calculating the derivatives of g in case 2.2 in the referenced paper.

> LinearSpacing

grid size for 1D interpolation, in calculating the derivatives of g in case 2.2 in the referenced paper.

### Structures

> binghamDataSpace

Data Fields

* double\*\* binghamVal_Z:    A pointer, pointing to a heap memory which stores the values of Z on interpolation nodes as Divide\<b1\<0 and Divide\<b2\<0.

> Divide

the dividing number, which is denoted as d in the referenced paper

## Function Documentation

