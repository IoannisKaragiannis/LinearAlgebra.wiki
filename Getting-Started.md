<img src="https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/LA.png" width="550" height="250">

I have only been working on Eclipse running on Ubuntu 14.04, hence I will only provide you with instructions assuming your IDE is Eclipse. You should find it out yourself how to adopt these instructions for different IDEs.

### Prerequisites

At least g++-4.9 compiler and C++14 enabled.
 

### Enable c++14

**_Step 1_:**
```
On your Eclipse environment, configure syntax parser:

Window -> Preferences -> C/C++ -> Build -> Settings -> Discovery -> CDT GCC Build-in Compiler Settings
In the text box entitled "Command to get compiler specs" append -std=c++14
The following screenshot displays the above mentioned settings
```

![c++14 in Eclipse](https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/c%2B%2B14_in_eclipse.png)

**_Step 2_:**
```
Right click on your project:

Properties -> C/C++ Build -> Settings -> Tool Settings -> GCC C++ Compiler -> Dialect
Put -std=c++14 into text box entitled 'other dialect flags'as shown below:
```
![c++14 in project](https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/c%2B%2B14_in_project.png)

### Compile at least with g++-4.9

**_Step 1_:**

Compile your project with at least g++-4.9 compiler (which includes C++14), so make sure
you have this compiler version on your linux-machine. 
```
$ sudo apt-get install python-software-properties
$ sudo add-apt-repository ppa:ubuntu-toolchain-r/test
$ sudo apt-get update
$ sudo apt-get install gcc-4.9 g++-4.9
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.9 60
```

**_Step 2_:**

```
In your Eclipse project force the compiler and the linker to be g++-4.9 as shown below
```
![compiler](https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/g%2B%2B4.9_compiler.png)

![linker](https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/g%2B%2B-4.9_linker.png)
