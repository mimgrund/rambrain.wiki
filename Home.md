Welcome to the rambrain wiki!

We are currently writing a paper that explains the exact use of rambrain. In the meantime, you may use the following quick-start to get booted. Alternatively, you may build the doxygen documentation using make doc or/and study the test cases in tests/*.cpp

# Dependencies
libaio pthreads openmp 

# Compile
cd build
cmake ..
make

# Install
make install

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