Testing single node sbatch script for MAX IV PReSTO installation

* using non-default neggia (explicitly modifying XDS.INP file)
* preferring NFS working directory, however data can be on GPFS
* using `neggia_sync_util --remove` to prevent 'dirty' system after crashed run

```
#!/bin/bash
#SBATCH -t 00:03:00
#SBATCH --nodes=1
#SBATCH -C mem256GB
#SBATCH --mem-per-cpu 4500
#SBATCH --exclusive
#SBATCH --exclude=cn[36-49]

# load modules
module load XDS Boost/1.66.0-PReSTO

# pickup custom neggia library
export NEGGIA_ROOT=/data/staff/common/maxiv/t_neg_166/sw

module remove Neggia/1.0.1-PReSTO
export NEGGIA_ROOT=/data/staff/common/maxiv/t_neg_166/sw
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$NEGGIA_ROOT/usr/local/lib
export PATH=$PATH:$NEGGIA_ROOT/usr/local/bin
export NEGGIA_PLUGIN=$NEGGIA_ROOT/usr/local/lib/dectris-neggia.so

# overwrite LIB in XDS.INP
sed -i '/LIB=/c\LIB='"$NEGGIA_PLUGIN" XDS.INP

# define current and working directory
# note: use shared directory out of gpfs
WDIR=/nfs/perf1/test/xdstmpdir.$SLURM_JOB_ID
CDIR=$(pwd)

# record host names
mpirun --map-by node -n $SLURM_JOB_NUM_NODES hostname

# clean synch-objs, SAFE ONLY for EXCLUSIVE jobs! 
mpirun --map-by node -n $SLURM_JOB_NUM_NODES neggia_sync_util --remove > /dev/null

# create working directory and copy XDS.INP
mkdir -p $WDIR
cp XDS.INP $WDIR
cd $WDIR

# run XDS
xds_par

# (optionaly) copy results to $CDIR

cd $CDIR
rm -rfd $WDIR

# clean	synch-objs, SAFE ONLY for EXCLUSIVE jobs!
mpirun --map-by node -n $SLURM_JOB_NUM_NODES neggia_sync_util --remove > /dev/null
```