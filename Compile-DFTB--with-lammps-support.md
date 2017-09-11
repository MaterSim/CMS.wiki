This page documents the compilation of DFTB+ with lammps support in Xsede-supermic cluster
http://www.hpc.lsu.edu/docs/guides.php?system=SuperMIC

## 1, load the proper modules in supermic
Currently Loaded Modulefiles:
- INTEL/14.0.2
- intel/14.0.2
- mvapich2/2.0/INTEL-14.0.2


## 2, Compile lammps
- download the most recent version of lammps (lammps-11Aug17) from http://lammps.sandia.gov/download.html 
- [qiangz@smic1]$ tar -xf lammps-stable.tar.gz
- [qiangz@smic1]$ cd lammps-11Aug17/src
- [qiangz@smic1 src]$ make mpi

This will end up with a compiled executable called __lmp_mpi__ in src directory

## 3, Compile lammps static library
To make it work with dftb+, we also need to compile a static library in /src by ivoking

- [qiangz@smic1 src]$$ gmake mpi mode=lib

which will return two library files called __liblammps.a__  and  __liblammps_mpi.a__

## 4, Compile lammps module 
- one needs to go to example/COUPLE/fortran_dftb

[qiangz@smic1 src]$ cd ../examples/COUPLE/fortran_dftb/

- modify the makefile as follows
```makefile
FC = mpif90 # replace with your Fortran compiler
CXX = mpic++ # replace with your C++ compiler
        $(FC) $(FFLAGS) simple.o -o simpleF.x liblammps_fortran.a $(LAMMPS_SRC)/liblammps_mpi.a  -lstdc++ /home/qiangz/impi-5-fftw3/lib/libfftw3.a
```

- [qiangz@smic1 fortran_dftb]$ make

This will generate the following new files
- __liblammps_fortran.a__ 
- __liblammps_fortran.so__
- __lammps.mod__

## 5, Compile DFTB+
The modified DFTB+ package (__dftb+_mvapich.tar__) was kindly offered by Dr Nir Goldman from LLNL.

- tar -xf dftb+_mvapich.tar
- cd dftb+_mvapich

Take a look at the README file before compilation, there would be a few files which one needs to change.

In __Makefile.objdir__
```makefile
        cp /home/qiangz/lammps-11Aug17/examples/COUPLE/fortran_dftb/lammps.mod $(OBJDIR)
```

In __sysmakes/make.x86_64-linux-ifort__
```makefile
FXX = mpif90
FXXOPT = -O2 -ip # -openmp

# Library paths
MKL_LIBDIR = $(MKLROOT)/lib/intel64
LAMMPS_DIR = /home/qiangz/lammps-11Aug17/examples/COUPLE/fortran_dftb
LAMMPS_DIR2 = /home/qiangz/lammps-11Aug17/src
LIB_BLAS   = -L$(MKL_LIBDIR) -Wl,--start-group \
  -lmkl_scalapack_lp64 -lmkl_intel_lp64 \
  -lmkl_intel_thread -lmkl_core \
  -lmkl_blacs_intelmpi_lp64 -lmkl_blacs_intelmpi_ilp64 \
  -Wl,--end-group
LIB_LAPACK =
LIB_LAPACK += $(LAMMPS_DIR)/liblammps_fortran.a $(LAMMPS_DIR2)/liblammps_mpi.a #liblammps_mvapich.a

# Any other libraries to be linked
OTHERLIBS = -liomp5 -lstdc++ -lpthread /home/qiangz/fftw-3.3.6/lib/libfftw3f.a

```

- $ cd prog_dftb/
- $ make








 

