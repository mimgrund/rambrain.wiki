Welcome to the rambrain wiki!

The use of rambrain may be found documented extensively in our submitted [paper](http://arxiv.org/abs/1510.06358). **Please cite this paper when using the library**. Additionally, you may use the following quick-start to get booted. Alternatively, you may build the [doxygen documentation] (http://mimgrund.github.io/rambrain/) using
``` bash
make rambrain_doc
```
or/and study the test cases in tests/*.cpp

If you find our work useful, we would be happy to receive a postcard! 

# Dependencies
* libaio
* pthreads
* openmp (for some tests)
* mpi (for a separate test)
* boost (if your compiler does not fully support c++11 regex like GCC < 4.9)

# Compatibility
* Currently only Linux version (in principle portable to other OS, please ask if needed)
* Compiler which (fully) supports C++11:
    * GCC >= 4.7
    * Clang >= 3.3 (Possibly lower but untested)
    * You need to get it to run on a different compiler? Just get in touch and we will see what we can do for you.

# Compile
``` bash
cd build
cmake ..
make
```
Several options can be specified for cmake, please see the top of the base CMakeLists.txt file for documentation. If you need to install with a custom path prefix, start with an empty build and pass -DCMAKE_INSTALL_PREFIX=/your/prefix/path to cmake. If you have compiled some libraries on your own and they are lingering in some non-standard dir, pass -DCMAKE_PREFIX_PATH=/path/to/custom/hierarchy. More information about how to tell cmake where to get standard things can be found under the [cmake wiki](http://www.cmake.org/Wiki/CMake_Useful_Variables)

# Install to system default locations
``` bash
make install
```

# Run tests
``` bash
cd bin
```
* ./rambrain-tests For all google test tests (rambrain_unitests and rambrain_integrationtests contain the respective subset only); Accepts all typical arguments which can be parsed by google test
* ./rambrain-configtest A separate test for config behaviour which is a bit more realistic compared to the unit tests
* ./rambrain-mpitest A separate test for mpi behaviour which is not compatible with gtest

# Basic usage
Link to rambrain when compiling your program. A simplistic usage example would be:
``` c++
#include <rambrain/managedPtr.h>

int main(int argc, char ** argv){
  const int x_max = 1024;
  const int y_max = 1024;
  
  //Allocation
  managedPtr<double> *arr[x_max];
  for(int x = 0;x<x_max;x++)
    arr[n] = new managedPtr<double>(y_max);
  
  //Set something in there;
  for(int x = 0;x<x_max;x++){
    adhereTo<double> glue(arr[x]);
    double *data = glue;
    for(int y = 0;y<y_max;y++){
      data[y] = sin(2.*M_PI*x/x_max)
               *sin(4*2.*M_PI*y/y_max);
    }
  }
  
  //Deallocation
  for(int x = 0;x<x_max;x++)
  delete arr[n];
  delete arr; 
};
```

# Planned features
* Directly using data on disk without loading it into memory before usage
* Multiple memory managers to use multiple strategies, e.g. one totally consecutive memory and one totally random access memory
* Multiple swap file locations in case a disk runs out of space
* Fancy strategy for hierarchical pointers
* .... (open for feature requests)