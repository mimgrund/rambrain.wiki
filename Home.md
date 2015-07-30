Welcome to the rambrain wiki!

We are currently writing a paper that explains the exact use of rambrain. In the meantime, you may use the following quick-start to get booted. Alternatively, you may build the doxygen documentation using make doc or/and study the test cases in tests/*.cpp

# Dependencies
* libaio
* pthreads
* openmp (for some tests)
* mpi (for a separate test)

# Compatibility
* Currently only Linux version (in principle portable to other OS, please ask if needed)
* Compiler which (fully) supports C++11:
    * GCC >= 4.7 (Currently we use regular expressions from c++11, this required GCC >= 4.9; this will be taken care of in the future=
    * Clang >= 3.3 (Possibly lower but untested)
    * You need to get it to run on a different compiler? Just get in touch and we will see what we can do for you.

# Compile
cd build
cmake ..
make

# Install to system default locations
make install

# Run tests
cd bin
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