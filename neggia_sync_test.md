Usage:
`neggia_sync_test master.h5 /entry/data/data_%06d 1:10 18 2 --bypassMetaData`

will read datasets '/entry/data/data_%06d' number 1,2,...,9 (i.e. indexing as in numpy) referenced by hdf5 master file 'master.h5' with 18 threads, using 2 threads per dataset.

So you can see output like this:

`h5filename: /data/staff/common/xds_test_jn/tau1-tau_2_master.h5`
`datasets: /entry/data/data_000001 /entry/data/data_000002 /entry/data/data_000003 /entry/data/data_000004 /entry/data/data_000005 /entry/data/data_000006 /entry/data/data_000007 /entry/data/data_000008 /entry/data/data_000009`
`*** Dataset info: ***`
       `entry: /entry/data/data_000001`
`dataTypeId(): 0`
  `dataSize(): 4`
  `isSigned(): 0`
       `dim(): 100 4371 4150`
 `isChunked(): 1`
 `chunkSize(): 1 4371 4150`
`*** Tets info: ***`
 `createIndexCache: 1`
`skipDecompression: 0`
   `bypassMetaData: 0`
`Building chunk index cache took: 6.37 ms`
`Mapping set id=0 to task id=0, dset=/entry/data/data_000001, range=0:50`
`Mapping set id=1 to task id=1, dset=/entry/data/data_000001, range=50:100`
`Mapping set id=2 to task id=2, dset=/entry/data/data_000002, range=0:50`
`Mapping set id=3 to task id=3, dset=/entry/data/data_000002, range=50:100`
`Mapping set id=4 to task id=4, dset=/entry/data/data_000003, range=0:50`
`Mapping set id=5 to task id=5, dset=/entry/data/data_000003, range=50:100`
`Mapping set id=6 to task id=6, dset=/entry/data/data_000004, range=0:50`
`Mapping set id=7 to task id=7, dset=/entry/data/data_000004, range=50:100`
`Mapping set id=8 to task id=8, dset=/entry/data/data_000005, range=0:50`
`Mapping set id=9 to task id=9, dset=/entry/data/data_000005, range=50:100`
`Mapping set id=10 to task id=10, dset=/entry/data/data_000006, range=0:50`
`Mapping set id=11 to task id=11, dset=/entry/data/data_000006, range=50:100`
`Mapping set id=12 to task id=12, dset=/entry/data/data_000007, range=0:50`
`Mapping set id=13 to task id=13, dset=/entry/data/data_000007, range=50:100`
`Mapping set id=14 to task id=14, dset=/entry/data/data_000008, range=0:50`
`Mapping set id=15 to task id=15, dset=/entry/data/data_000008, range=50:100`
`Mapping set id=16 to task id=16, dset=/entry/data/data_000009, range=0:50`
`Mapping set id=17 to task id=17, dset=/entry/data/data_000009, range=50:100`
`*** Reading multiple datasets ... ***`
`Reading (0) took: 2778.72 ms, 23.50 pk GB/s, 1676.5 MB/s, ntasks: 18`
`Reading (1) took: 2701.92 ms, 24.17 pk GB/s, 1724.2 MB/s, ntasks: 18`
`Reading (2) took: 2935.89 ms, 22.24 pk GB/s, 1586.8 MB/s, ntasks: 18`
`Reading (3) took: 2693.56 ms, 24.24 pk GB/s, 1729.5 MB/s, ntasks: 18`
`Reading (4) took: 2750.79 ms, 23.74 pk GB/s, 1693.5 MB/s, ntasks: 18`