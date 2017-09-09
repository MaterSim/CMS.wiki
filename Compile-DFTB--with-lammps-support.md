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
MKL_LIBDIR = ($MKLROOT)/lib/intel64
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
OTHERLIBS = -liomp5 -lstdc++ -lpthread /home/qiangz/fftw3-impi5/lib/libfftw3.a

```

- $ cd prog_dftb/
- $ make


## 6, Trouble shooting

However, the above actions didn't lead to a successful compilation.
It failed at the very end.

```makefile
cp /home/qiangz/lammps-11Aug17/examples/COUPLE/fortran_dftb/lammps.mod ./_obj_x86_64-linux-ifort
make[1]: Entering directory `/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort'
mkdir -p _dir_extlib_fixslib
make -C _dir_extlib_fixslib \
          -f /home/qiangz/dftb+_mvapich/src/prg_dftb/../../extlib/fixslib/Makefile.dpint \
          SRCDIR=/home/qiangz/dftb+_mvapich/src/prg_dftb/../../extlib/fixslib \
          OBJDIR=/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_dir_extlib_fixslib \
          STAMPFILE=/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_extlib_fixslib
make[2]: Entering directory `/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_dir_extlib_fixslib'
make[2]: `/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_extlib_fixslib' is up to date.
make[2]: Leaving directory `/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_dir_extlib_fixslib'
mkdir -p _dir_extlib_xmlf90
make -C _dir_extlib_xmlf90 \
          -f /home/qiangz/dftb+_mvapich/src/prg_dftb/../../extlib/xmlf90/Makefile.dpint \
          SRCDIR=/home/qiangz/dftb+_mvapich/src/prg_dftb/../../extlib/xmlf90 \
          OBJDIR=/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_dir_extlib_xmlf90 \
          STAMPFILE=/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_extlib_xmlf90
make[2]: Entering directory `/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_dir_extlib_xmlf90'
make[2]: Nothing to be done for `all'.
make[2]: Leaving directory `/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort/_dir_extlib_xmlf90'
mpif90  -o dftb+ main.o mpiglobal.o fixslib.o dftb+.o shift.o accuracy.o common_types.o allocate.o geoopt.o conjgrad.o linmin.o constants.o stepdesc.o mainio.o sparse2dense.o memman.o periodic.o sort.o message.o bisection.o linkedlist.o simple_algebra.o fileid.o blasroutines.o blas.o fifo.o charmanip.o initprogram.o disp_uff.o disp_common.o error_function.o diis_mixer.o lapackroutines.o lapack.o scc.o coulomb.o timer.o extcharge.o charge_constraints.o short_gamma.o dummy_thermostat.o md_common.o ranlux.o slako_cont.o slako_eq_grid.o interpolation.o orbital_equiv.o nhc_thermostat.o energies.o temp_profile.o simple_mixer.o numericalDerivs.o thermostat.o berendsen_thermostat.o andersen_thermostat.o spin.o disp_slaterkirkwood.o broyden_mixer.o thirdorder.o parallel.o etemp.o hermite.o fact.o md_integrator.o velocity_verlet.o lammps_integrator.o inputdata_.o rep_cont.o rep_poly.o rep_spline.o dispersion.o type_geometry.o intrinsicpr.o mixer_adt.o anderson_mixer.o scc_init.o dftb_pls_u.o eigensolver.o nonscc.o sk.o populations.o constraints.o angmomentum.o qm.o potentials.o formatout.o xmlf90.o eigenvects.o parser.o stringlist.o hsdutils2.o hsdparser.o xmlutils.o hsdutils.o tokenreader.o unitconversion.o disp_uff_data.o general_list.o oldcompat.o wrapped_pointers.o type_geometry_hsd.o old_sk_data.o stressTensor.o taggedout.o densitymatrix.o repulsive.o spinorbit.o forces.o  -L./_dir_extlib_xmlf90 -lxmlf90  -L./_dir_extlib_fixslib -lmpifx -lscalapackfx -lfix    /home/qiangz/lammps-11Aug17/examples/COUPLE/fortran_dftb/liblammps_fortran.a /home/qiangz/lammps-11Aug17/src/liblammps_mpi.a   -L(KLROOT)/lib/intel64 -Wl,--start-group -lmkl_intel_lp64 -lmkl_intel_thread -lmkl_core -Wl,--end-group -liomp5 -lstdc++ -lpthread /home/qiangz/fftw3-impi5/lib/libfftw3.a
/bin/sh: -c: line 0: syntax error near unexpected token `('
/bin/sh: -c: line 0: `mpif90  -o dftb+ main.o mpiglobal.o fixslib.o dftb+.o shift.o accuracy.o common_types.o allocate.o geoopt.o conjgrad.o linmin.o constants.o stepdesc.o mainio.o sparse2dense.o memman.o periodic.o sort.o message.o bisection.o linkedlist.o simple_algebra.o fileid.o blasroutines.o blas.o fifo.o charmanip.o initprogram.o disp_uff.o disp_common.o error_function.o diis_mixer.o lapackroutines.o lapack.o scc.o coulomb.o timer.o extcharge.o charge_constraints.o short_gamma.o dummy_thermostat.o md_common.o ranlux.o slako_cont.o slako_eq_grid.o interpolation.o orbital_equiv.o nhc_thermostat.o energies.o temp_profile.o simple_mixer.o numericalDerivs.o thermostat.o berendsen_thermostat.o andersen_thermostat.o spin.o disp_slaterkirkwood.o broyden_mixer.o thirdorder.o parallel.o etemp.o hermite.o fact.o md_integrator.o velocity_verlet.o lammps_integrator.o inputdata_.o rep_cont.o rep_poly.o rep_spline.o dispersion.o type_geometry.o intrinsicpr.o mixer_adt.o anderson_mixer.o scc_init.o dftb_pls_u.o eigensolver.o nonscc.o sk.o populations.o constraints.o angmomentum.o qm.o potentials.o formatout.o xmlf90.o eigenvects.o parser.o stringlist.o hsdutils2.o hsdparser.o xmlutils.o hsdutils.o tokenreader.o unitconversion.o disp_uff_data.o general_list.o oldcompat.o wrapped_pointers.o type_geometry_hsd.o old_sk_data.o stressTensor.o taggedout.o densitymatrix.o repulsive.o spinorbit.o forces.o  -L./_dir_extlib_xmlf90 -lxmlf90  -L./_dir_extlib_fixslib -lmpifx -lscalapackfx -lfix    /home/qiangz/lammps-11Aug17/examples/COUPLE/fortran_dftb/liblammps_fortran.a /home/qiangz/lammps-11Aug17/src/liblammps_mpi.a   -L(KLROOT)/lib/intel64 -Wl,--start-group -lmkl_intel_lp64 -lmkl_intel_thread -lmkl_core -Wl,--end-group -liomp5 -lstdc++ -lpthread /home/qiangz/fftw3-impi5/lib/libfftw3.a'
make[1]: *** [dftb+] Error 1
make[1]: Leaving directory `/home/qiangz/dftb+_mvapich/src/prg_dftb/_obj_x86_64-linux-ifort'
make: *** [_obj_x86_64-linux-ifort] Error 2
```

Now in contact with Dr Goldman, will update it if there is any progress






 

