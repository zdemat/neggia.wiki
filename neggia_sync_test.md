Usage:
`neggia_sync_test master.h5 /entry/data/data_%06d 1:10 18 2 --bypassMetaData`

will read datasets '/entry/data/data_%06d' number 1,2,...,9 (i.e. indexing as in numpy) referenced by hdf5 master file 'master.h5' with 18 threads, using 2 threads per dataset.

So you can see output like this:

```
h5filename: /data/staff/common/xds_test_jn/tau1-tau_2_master.h5
datasets: /entry/data/data_000001 /entry/data/data_000002 /entry/data/data_000003 /entry/data/data_000004 /entry/data/data_000005 /entry/data/data_000006 /entry/data/data_000007 /entry/data/data_000008 /entry/data/data_000009
*** Dataset info: ***
       entry: /entry/data/data_000001
dataTypeId(): 0
  dataSize(): 4
  isSigned(): 0
       dim(): 100 4371 4150
 isChunked(): 1
 chunkSize(): 1 4371 4150
*** Tets info: ***
 createIndexCache: 1
skipDecompression: 0
   bypassMetaData: 0
Building chunk index cache took: 6.37 ms
Mapping set id=0 to task id=0, dset=/entry/data/data_000001, range=0:50
Mapping set id=1 to task id=1, dset=/entry/data/data_000001, range=50:100
Mapping set id=2 to task id=2, dset=/entry/data/data_000002, range=0:50
Mapping set id=3 to task id=3, dset=/entry/data/data_000002, range=50:100
Mapping set id=4 to task id=4, dset=/entry/data/data_000003, range=0:50
Mapping set id=5 to task id=5, dset=/entry/data/data_000003, range=50:100
Mapping set id=6 to task id=6, dset=/entry/data/data_000004, range=0:50
Mapping set id=7 to task id=7, dset=/entry/data/data_000004, range=50:100
Mapping set id=8 to task id=8, dset=/entry/data/data_000005, range=0:50
Mapping set id=9 to task id=9, dset=/entry/data/data_000005, range=50:100
Mapping set id=10 to task id=10, dset=/entry/data/data_000006, range=0:50
Mapping set id=11 to task id=11, dset=/entry/data/data_000006, range=50:100
Mapping set id=12 to task id=12, dset=/entry/data/data_000007, range=0:50
Mapping set id=13 to task id=13, dset=/entry/data/data_000007, range=50:100
Mapping set id=14 to task id=14, dset=/entry/data/data_000008, range=0:50
Mapping set id=15 to task id=15, dset=/entry/data/data_000008, range=50:100
Mapping set id=16 to task id=16, dset=/entry/data/data_000009, range=0:50
Mapping set id=17 to task id=17, dset=/entry/data/data_000009, range=50:100
*** Reading multiple datasets ... ***
Reading (0) took: 2778.72 ms, 23.50 pk GB/s, 1676.5 MB/s, ntasks: 18
Reading (1) took: 2701.92 ms, 24.17 pk GB/s, 1724.2 MB/s, ntasks: 18
Reading (2) took: 2935.89 ms, 22.24 pk GB/s, 1586.8 MB/s, ntasks: 18
Reading (3) took: 2693.56 ms, 24.24 pk GB/s, 1729.5 MB/s, ntasks: 18
Reading (4) took: 2750.79 ms, 23.74 pk GB/s, 1693.5 MB/s, ntasks: 18
-bash-4.2$ /data/staff/common/maxiv/t_neg_166/sw/usr/local/bin/neggia_sync_test /data/staff/common/xds_test_jn/tau1-tau_2_master.h5 /entry/data/data_%06d 1:10 36 4 --bypassMetaData 
h5filename: /data/staff/common/xds_test_jn/tau1-tau_2_master.h5
datasets: /entry/data/data_000001 /entry/data/data_000002 /entry/data/data_000003 /entry/data/data_000004 /entry/data/data_000005 /entry/data/data_000006 /entry/data/data_000007 /entry/data/data_000008 /entry/data/data_000009
*** Dataset info: ***
       entry: /entry/data/data_000001
dataTypeId(): 0
  dataSize(): 4
  isSigned(): 0
       dim(): 100 4371 4150
 isChunked(): 1
 chunkSize(): 1 4371 4150
*** Tets info: ***
 createIndexCache: 1
skipDecompression: 0
   bypassMetaData: 0
Building chunk index cache took: 6.49 ms
Mapping set id=0 to task id=0, dset=/entry/data/data_000001, range=0:25
Mapping set id=1 to task id=1, dset=/entry/data/data_000001, range=25:50
Mapping set id=2 to task id=2, dset=/entry/data/data_000001, range=50:75
Mapping set id=3 to task id=3, dset=/entry/data/data_000001, range=75:100
Mapping set id=4 to task id=4, dset=/entry/data/data_000002, range=0:25
Mapping set id=5 to task id=5, dset=/entry/data/data_000002, range=25:50
Mapping set id=6 to task id=6, dset=/entry/data/data_000002, range=50:75
Mapping set id=7 to task id=7, dset=/entry/data/data_000002, range=75:100
Mapping set id=8 to task id=8, dset=/entry/data/data_000003, range=0:25
Mapping set id=9 to task id=9, dset=/entry/data/data_000003, range=25:50
Mapping set id=10 to task id=10, dset=/entry/data/data_000003, range=50:75
Mapping set id=11 to task id=11, dset=/entry/data/data_000003, range=75:100
Mapping set id=12 to task id=12, dset=/entry/data/data_000004, range=0:25
Mapping set id=13 to task id=13, dset=/entry/data/data_000004, range=25:50
Mapping set id=14 to task id=14, dset=/entry/data/data_000004, range=50:75
Mapping set id=15 to task id=15, dset=/entry/data/data_000004, range=75:100
Mapping set id=16 to task id=16, dset=/entry/data/data_000005, range=0:25
Mapping set id=17 to task id=17, dset=/entry/data/data_000005, range=25:50
Mapping set id=18 to task id=18, dset=/entry/data/data_000005, range=50:75
Mapping set id=19 to task id=19, dset=/entry/data/data_000005, range=75:100
Mapping set id=20 to task id=20, dset=/entry/data/data_000006, range=0:25
Mapping set id=21 to task id=21, dset=/entry/data/data_000006, range=25:50
Mapping set id=22 to task id=22, dset=/entry/data/data_000006, range=50:75
Mapping set id=23 to task id=23, dset=/entry/data/data_000006, range=75:100
Mapping set id=24 to task id=24, dset=/entry/data/data_000007, range=0:25
Mapping set id=25 to task id=25, dset=/entry/data/data_000007, range=25:50
Mapping set id=26 to task id=26, dset=/entry/data/data_000007, range=50:75
Mapping set id=27 to task id=27, dset=/entry/data/data_000007, range=75:100
Mapping set id=28 to task id=28, dset=/entry/data/data_000008, range=0:25
Mapping set id=29 to task id=29, dset=/entry/data/data_000008, range=25:50
Mapping set id=30 to task id=30, dset=/entry/data/data_000008, range=50:75
Mapping set id=31 to task id=31, dset=/entry/data/data_000008, range=75:100
Mapping set id=32 to task id=32, dset=/entry/data/data_000009, range=0:25
Mapping set id=33 to task id=33, dset=/entry/data/data_000009, range=25:50
Mapping set id=34 to task id=34, dset=/entry/data/data_000009, range=50:75
Mapping set id=35 to task id=35, dset=/entry/data/data_000009, range=75:100
*** Reading multiple datasets ... ***
Reading (0) took: 3023.83 ms, 21.60 pk GB/s, 1540.6 MB/s, ntasks: 36
Reading (1) took: 2574.35 ms, 25.37 pk GB/s, 1809.6 MB/s, ntasks: 36
Reading (2) took: 2485.07 ms, 26.28 pk GB/s, 1874.6 MB/s, ntasks: 36
Reading (3) took: 2327.10 ms, 28.06 pk GB/s, 2001.9 MB/s, ntasks: 36
Reading (4) took: 2378.31 ms, 27.46 pk GB/s, 1958.8 MB/s, ntasks: 36
```