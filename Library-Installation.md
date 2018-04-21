<img src="https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/LA.png" width="500" height="250">

### Download the library

**_Step 1_:**
Download the current repository from the 'Clone or Download' button as shown below
![](https://github.com/IoannisKaragiannis/LinearAlgebra/blob/master/images/LinearAlgebraLibrary/download_repo.png)

or even better, download the most recent release from [releases](https://github.com/IoannisKaragiannis/LinearAlgebra/releases).

**_Step 2_:**

If the unzip command isn't already installed on your system, then run:
```
$ sudo apt-get install unzip
```

Unzip the file. Make sure you are root so you have all transferring/deleting permissions).

```
$ sudo su
$ cd /home/user_name/Downloads
$ sudo unzip LinearAlgebra-master.zip 
$ cp -r LinearAlgebra-master/. /your_path/LinearAlgebra/
```
Clean your *Downloads* folder

```
$ rm -r LinearAlgebra-master
$ rm -r LinearAlgebra-master.zip
```

Now the *LinearAlgebra*  containing all the necessary header files should lay under the */your_path/LinearAlgebra* directory. Could it be more simple? You can always store the LinearAlgebra anywhere you prefer. Even in your project's directory. It's totally up to you.

### Link the library to your project

In your project, add where necessary this line:

```c++
#include </your_path/LinearAlgebra/include/base.h>
```
That was it. Enjoy!