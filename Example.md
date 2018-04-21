<img src="https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/LA.png" width="550" height="250">

I have saved the *LinearAlgebra* under */usr/local/LinearAlgebra* directory.

```c++
#include <iostream>
#include </usr/local/LinearAlgebra/include/base.h>

using namespace aglebra;

int main(){
  clear_file(LOG_ERROR_FILE);
  clear_file(LOG_FILE);
  clear_file(WARNING_FILE);
  try{
	//Vectors' and matricies' declaration:
	vec v1, v2, v3;
	mat m1, m2, m3;
	
	//Use a string of values to define a vector:
	v1 = "[0.5 -2 4.7 -0.9 8.6 11.3]";
	v2 = "[-1 4.5 -5.9 44 -2.3 6.7]";
		
	//Add vectors v1 and v2
	v3 = v1 + v2;

	//Calculate the mean value of v1
	float mean_v1 = mean(v1);

	//Calculate the dot product of v1, v2
	float dot_v1v2 = dot(v1, v2);
		
	//Calculate the norm of v3
	float norm_v3 = norm(v3);

	// print out the results
	printf("v1 = "); print(v1);
	printf("v2 = "); print(v2);
	printf("v3 = "); print(v3);
	printf("mean(v1) = %.3f \n", mean_v1);
	printf("dot(v1,v2) = %.3f \n", dot_v1v2);
	printf("norm(v3) = %.3f \n", norm_v3);

	//Use a string to define a matrix
	m1 = "[7 2 1;0 3 -1;-3 4 -2]";

	//Calculate the inverse of matrix m1:
	m2 = inv(m1);

	// Confirm that m1*m2 equals to the identity matrix
	m3 = m1 * m2;

	// print out the results
	printf("\n");
	printf("m1 = \n"); print(m1);
	printf("\n");
	printf("inv(m1) = \n"); print(m2);
	printf("\n");
	printf("m1*inv(m1) = \n"); print(m3);
	printf("\n");
	
	cmat A(3,3), A_H;
	// Determine a hermitian matrix
	// It should be equal to its conjugate transpose
	A(0,0) = 2; A(0,1) = 2.+1i; A(0,2) = 4;
	A(1,0) = 2.-1i; A(1,1) = 3; A(1,2) = 1i;
	A(2,0) = 4; A(2,1) = -1i; A(2,2) = 1;

	// Check if the defined matrix is hermitian
	if ( is_hermitian(A) ){
		printf("'A' is indeed a hermitian matrix! \n");
	}

	A_H = conj_transpose(A);

	printf("\n");
	printf("A = \n"); print(A);
	printf("\n");
	printf("A_H = \n"); print(A_H);

   }catch(const std::exception& e){
	std::cerr << "EXCEPTION CAUGHT: " << e.what() << std::endl;
	return EXIT_FAILURE;
   }

   return EXIT_SUCCESS;
}


```
If you run this program and see the output below, you have successfully installed and linked
the *LinearAlgebra* library to your project. Congratulations! Enjoy!

```
v1 = [ 0.5 -2 4.7 -0.9 8.6 11.3 ]
v2 = [ -1 4.5 -5.9 44 -2.3 6.7 ]
v3 = [ -0.5 2.5 -1.2 43.1 6.3 18 ]
mean(v1) = 3.700 
dot(v1,v2) = -20.900 
norm(v3) = 47.215 

m1 = 
| 7 2 1 |
| 0 3 -1 |
| -3 4 -2 |

inv(m1) = 
| -2 8 -5 |
| 3 -11 7 |
| 9 -34 21 |

m1*inv(m1) = 
| 1 0 0 |
| 1.77636e-15 1 0 |
| 2.66454e-15 0 1 |

'A' is indeed a hermitian matrix! 

A = 
| 2+0i  2+1i  4+0i |
| 2-1i  3+0i  0+1i |
| 4+0i  -0-1i  1+0i |

A_H = 
| 2+0i  2+1i  4+0i |
| 2-1i  3+0i  -0+1i |
| 4+0i  0-1i  1+0i |

```
