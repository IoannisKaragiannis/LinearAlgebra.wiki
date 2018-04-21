### UNIT TEST

Look at the [unit test](https://github.com/IoannisKaragiannis/LinearAlgebra/tree/master/tests/unit_test) folder.


### SPEED TESTS

The following script reveals how simple it is to run the speed tests.

```c++
#include <iostream>
#include </usr/local/LinearAlgebra/include/base.h>

int main(){
  clear_file(LOG_ERROR_FILE);
  clear_file(LOG_FILE);
  clear_file(WARNING_FILE);
  try{
	test_speed_of_basic_operations(4);

   }catch(const std::exception& e){
	std::cerr << "EXCEPTION CAUGHT: " << e.what() << std::endl;
	return EXIT_FAILURE;
   }

   return EXIT_SUCCESS;
}
```

If you run the above mentioned script you should get something similar to this. 

```
addition of two squared (4x4) matrices lasted 0.001 [ms]
transposition of a squared (4x4) matrix lasted 0.002 [ms]
normal-multiplication of two squared (4x4) matrices lasted 0.002 [ms]
strassen-multiplication of two squared (4x4) matrices lasted 0.236 [ms]
inversion of a squared (4x4) matrix lasted 0.002 [ms]
```

Of course it depends on your machine.
MY MACHINE DETAILS: Intel® Core™ i3 CPU M 330 @ 2.13GHz × 4 (64-bit), 8GB RAM.

The table below summarizes the speed-performance of some basic operations of this library.

|  SIZE   |  INVERSION  |  ADDITION   | TRANSPOSITION |  MULTIPLICATION |   STRASSEN   |
|---------|-------------|-------------|---------------|-----------------|--------------|
|   4x4   |   2e-6 [s]  |   2e-6 [s]  |   1e-6 [s]    |   2e-6 [s]      |   2.3e-4 [s] |
|  10x10  | 1.1e-5 [s]  |   2e-6 [s]  |   3e-6 [s]    |   7e-6 [s]      |     6e-3 [s] |
|  50x50  | 4.2e-4 [s]  | 2.7e-5 [s]  | 1.7e-5 [s]    | 2.9e-4 [s]      |   6.5e-2 [s] |
| 100x100 | 2.9e-3 [s]  | 1.4e-4 [s]  | 5.3e-5 [s]    | 2.1e-3 [s]      |   1.1e-1 [s] |
| 250x250 | 4.4e-2 [s]  | 1.2e-3 [s]  | 5.3e-4 [s]    | 2.6e-2 [s]      |   2.4e-1 [s] |
| 500x500 | 4.7e-1 [s]  | 4.6e-3 [s]  | 3.2e-3 [s]    |   2e-1 [s]      |   7.3e-1 [s] |
|1000x1000|    9.8 [s]  | 1.6e-2 [s]  | 1.9e-2 [s]    |    1.9 [s]      |      2.9 [s] |
|4000x4000|    866 [s]  | 2.4e-1 [s]  | 3.8e-1 [s]    |    115 [s]      |       91 [s] |
 
In conclusion, inversion is computatioanlly expensive and is therefore not recommended for large matrices. Addition and transposition are not that heavy. Multiplication and Strassen-multiplication are also not recommended for large matrices, both time-wise and memory wise. Consider that a 4000x4000 matrix occupies 128 MB. And we would need three times this memory for a single multiplication. It is worth-mentioning that although the Strassen multiplication adds no value for small matrices, it decreases the computational time significantly as the matrices' size grow. I implemented the Strassen multiplication algorithm based on [Strassen](https://en.wikipedia.org/wiki/Strassen_algorithm).