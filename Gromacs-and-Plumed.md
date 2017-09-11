This page documents the compilation of Gromac and Plumed in Xsede-supermic cluster
http://www.hpc.lsu.edu/docs/guides.php?system=SuperMIC

## 1, load the proper modules in supermic
Currently Loaded Modulefiles:
- INTEL/14.0.2
- intel/14.0.2
- mvapich2/2.0/INTEL-14.0.2
- cuda/6.5
- gcc/4.9.0
- cmake/2.8.12/INTEL-14.0.2


## 2, build fftw3.3.6 with the default Intel 14.0.2 compiler
- download fftw-3.3.6-pl2.tar.gz
- tar -xvzf fftw-3.3.6-pl2.tar.gz
- cd fftw-3.3.6-pl2
- ./configure --prefix="/HOME_Directory/fftw-3.3.6" --enable-float --enable-sse2 --enable-shared --enable-avx CC=icc CXX=icpc FC=ifort F77=ifort
- make
- make check > check.log

__remember to make sure your make works__

- create a directory called fftw-3.3.6 under $HOME before make install.
- mkdir $HOME/fftw-3.3.6
- make install

- Add paths to .bash_profile under your $HOME, i.e. add the following lines:
``` makefile
#add path to fftw 3.3.6 
export PATH=/project/ychen64/fftw-3.3.6/bin:$PATH
export LD_LIBRARY_PATH=/project/ychen64/fftw-3.3.6/lib:$LD_LIBRARY_PATH
export LIBRARY_PATH=/project/ychen64/fftw-3.3.6/lib:$LIBRARY_PATH
export PKG_CONFIG_PATH=/project/ychen64/fftw-3.3.6/lib/pkgconfig:$PKG_CONFIG_PATH
export LD_INCLUDE_PATH=/project/ychen64/fftw-3.3.6/include:$LD_INCLUDE_PATH
#end
```

- source .bash_profile to take effect the change.