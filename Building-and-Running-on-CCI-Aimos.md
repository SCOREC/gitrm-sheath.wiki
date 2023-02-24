The following instructions were created for the yg/wachspress branch (tested @ 551588b).

## connect to AiMOS

```
ssh dcsfen02
```

## environment 

```
module use /gpfs/u/software/dcs-rhel8-spack-install/v0162gccSpectrum/lmod/linux-rhel8-ppc64le/Core/
module load spectrum-mpi/10.4-2ycgnlq
module load cmake/3.20.0/1
module load netcdf-cxx4/4.3.1-gdysz4t
module load cuda/11.1-3vj4c72

export root=$PWD

export OMPI_CXX=$root/kokkos/bin/nvcc_wrapper
export OMPI_CC=gcc
```

## install kokkos

```
#!/bin/bash -e

kk=$PWD/build-dcs-gcc84-kokkos/
git clone https://github.com/kokkos/kokkos.git
mkdir -p $kk
cmake -S kokkos -B $kk \
  -DCMAKE_CXX_COMPILER=$PWD/kokkos/bin/nvcc_wrapper \
  -DKokkos_ARCH_VOLTA70=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DKokkos_ENABLE_OPENMP=off \
  -DKokkos_ENABLE_CUDA=on \
  -DKokkos_ENABLE_CUDA_LAMBDA=on \
  -DKokkos_ENABLE_DEBUG=off \
  -DKokkos_ENABLE_PROFILING=on \
  -DCMAKE_INSTALL_PREFIX=$kk/install
cmake --build $kk --target install -j 24
```

## build gitrm-sheath branch yg/wachspress

```
bdir=$PWD/build-GPU
cmake -S gitrm-sheath -B $bdir \
-DKokkos_DIR=$PWD/build-dcs-gcc84-kokkos/install/lib64/cmake/Kokkos \
-DCMAKE_CXX_COMPILER=$PWD/build-dcs-gcc84-kokkos/install/bin/nvcc_wrapper \
-DCMAKE_INSTALL_PREFIX=$bdir/install
cmake --build $bdir
```

## run

Create a file named `submitAimos.sh` with the following contents:

```
#!/bin/bash
set -x
sbatch -N 1 -n 1 -t 10 --gres=gpu:6 ./runAimos.sh
set +x
```

Create a file named `runAimos.sh` with the following contents:

```
#!/bin/bash
# load required modules during run
module use /gpfs/u/software/dcs-rhel8-spack-install/v0162gccSpectrum/lmod/linux-rhel8-ppc64le/Core/
module load spectrum-mpi/10.4-2ycgnlq
module load netcdf-cxx4/4.3.1-gdysz4t
module load cuda/11.1-3vj4c72

# Cyclone case with 37k mesh elements
build-GPU/test/GitrmSheathWachspress_Demo 2
```

Make the files executable:

```
chmod +x runAimos.sh submitAimos.sh
```

Copy the test mesh:

```
cp ~/barn-shared/mpasMeshes/ocean.QU.480km.151209.nc .
```

Submit the job:

```
./submitAimos.sh
```

The output will be in a file named `slurm-<jobid>.out`.