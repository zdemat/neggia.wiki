# neggia/synchronization experimental project

Decreased performance of Dectris-neggia plugin can be experienced with current (Nov 2017) GPFS filesystems.

The original neggia is extended here with:
1. few simple tools to test some aspects of the library
2. shared memory synchronization mechanism to ensure atomicity of I/O operations

The project is rather experimental and its aim is to clear the origin of possible performance bottlenecks rather than providing a final high performance solution.

TODO:
1. improve memory handling in synchronized Dataset methods 
2. add Boost into CMake
3. provide control with env variables
4. discuss idea of a unique file:dataset id
