Below are notes and hints for building the Checkpoint project:

#Build 1:
Versions:
* HPX: V1.0.0 (AGAS: V3.0), Git: da3fd176cd
* Boost: V1.64.0
* Hwloc: V1.11.0

Build:
* Type: release
* Date: May  5 2017 09:48:58
* Platform: linux
* Compiler: GNU C++ version 6.3.0
* Standard Library: GNU libstdc++ version 20161221
* Allocator: tcmalloc
Notes:
* I used cmake/3.7.2 --I had to manually set the compiler, CMake does not pick up the module
  * Created a ticket to report the issue to Ali
* I have to add a path to the pxfs header files and the library 
explicity in the CMakeList.txt
* I have to set -DHPX_DIR
