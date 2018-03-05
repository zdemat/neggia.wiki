# neggia_sync

## synchronized neggia - A prototyping project

Decreased performance [1] of the [Dectris-neggia plugin](https://github.com/dectris/neggia) can be experienced with current (Nov&nbsp;2017) GPFS filesystems.

The original neggia is extended here with:
1. few simple tools to test some aspects of the library
2. shared memory synchronization mechanism to ensure atomicity of I/O operations

Synchronized neggia is _a prototyping project_ and it aims to uncover origins of possible performance bottlenecks rather than providing a final robust and high performance solution.

## Components
1. dectris-neggia plugin
2. [monitor utility](neggia_sync_util)
3. [test utility](neggia_sync_test)

## Settings

Setting environment variable NEGGIA_SYNC_DISABLE will effectively disable the synchronization during data reads. This may be useful for testing.
```
export NEGGIA_SYNC_DISABLE=1
```

## Build & install

Please note we are in **synch** branch !
So remember to checkout **synch** branch after download:
1. git clone ...
2. cd neggia
3. **git checkout synch**

and then proceed with normal installation
1. mkdir -p build; cd build
2. cmake ..
3. make
4. make install DESTDIR=/root_or_any_directory

## References
1. PReSTO - MX sw stack: _XDS, XDSAPP benchmark at Aurora vs. Triolith_, https://www.nsc.liu.se/support/presto/Triolith_vs_Aurora/