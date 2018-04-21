![LA](https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/LA.png =250x250)

<img src="https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/LA.png" width="500">


Welcome to the LinearAlgebra wiki!


## What is the LinearAlgebra library?

It's an easy-to-install linear algebra library. It consists of two major classes, _**Vec**_ standing for vector
and _**Mat**_ standing for matrix together with a set of accompanying functions and operations.
This library might be useful for projects within the field of signal/image processing,
machine learning, and in general in any kind of academic/scientific project.

Inside the _**Vec**_ class the MAX_ACCEPTABLE_VECTOR_SIZE variable is defined. This variable is set to 16000. Bare in mind that a vector of this size, given that it contains *double* values, would require 128 [KB] of memory. Respectively a 16000x16000 matrix would take 2 [GB] of memory. 2 [GB] for the instantiation of a single matrix object. Not to mention the CPU usage in case one decides to invert or multiply such large matrices. Therefore, this variable is introduced in order to protect non-experienced users from destroying their computer's memory. If you indeed have way more resources (RAM, CPU, etc.) than this library assumes, you can go under your responsibility and increase the value of this variable.

This is a header-only library which means you don't have to worry about different platforms where the library might be used. This header-only library simplifies the build process. You don't need to build the library, and you don't need to specify the compiled library during the link step of the build. 

To clear things out, this library is intended to be used on Linux OS. I cannot guarantee anything regarding its performance on different OS.