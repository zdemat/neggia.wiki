# synchronized-neggia - a prototyping project

Decreased performance of the [Dectris-neggia plugin](https://github.com/dectris/neggia) can be experienced with current (Nov 2017) GPFS filesystems.

The original neggia is extended here with:
1. few simple tools to test some aspects of the library
2. shared memory synchronization mechanism to ensure atomicity of I/O operations

This is a prototyping project and its aim is to uncover the origin of possible performance bottlenecks rather than providing a final robust and high performance solution.

TODO:
1. improve memory handling in synchronized Dataset methods 
2. add Boost into CMake
3. provide control with env variables
4. discuss idea of a unique file:dataset id
5. std::put_time in gcc<5

Build & install:
1. ....

References:
1. PReSTO - MX sw stack, https://www.nsc.liu.se/support/presto/