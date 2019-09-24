

1. Intel compiler suite should have been installed (Refer to [Prerequisite-installations]( https://github.com/shreeja7/vasp-installation-etc/wiki/) in this document)
2. Install OpenMPI as in [Prerequisite-installations]( https://github.com/shreeja7/vasp-installation-etc/wiki/)
3. Do `source /opt/intel/compilers_and_libraries_2017.0.098/linux/bin/compilervars.sh intel64` if not done earlier.
4. `sudo apt-get install build-essential libfftw*`
5. You should also probably install libblas and liblapack libraries from synaptic package manger. Or do `sudo apt-get install liblapack-dev liblapack3 libopenblas-base libopenblas-dev`. 
6. Download OpenBLAS from http://www.openblas.net/
   1. Enter folder: `make FC=gfortran CC=gcc USE_THREAD=0 TARGET=SANDYBRIDGE`  (no space before sandybridge, mind you)
   2. Library libopenblas_sandybridge-r0.2.18.a is created in /home/shreeja/build/OpenBLAS-0.2.18
   3. Then you can do `make PREFIX=/home/shreeja/build/OpenBLAS-0.2.19 install`

7. Download ScaLAPACK from http://www.netlib.org/scalapack/ tarball and install it as follows:
   1. Extract and go inside. Copy SLmake.inc.example to SLmake.inc and make following edits in it:
      1. `BLASLIB       = -L/home/mslab/build/OpenBLAS-0.2.19/lib -lopenblas`
      2. `LAPACKLIB     = $(BLASLIB)`
      3. Then `make`
      4. If you get libopenblas (or some library) not found, then you need to install these. Do `sudo apt-get install liblapack-dev liblapack3 libopenblas-base libopenblas-dev`. Then again `make`.
8. *Don’t know if it’s required* Download LAPACK from http://www.netlib.org/lapack/#_lapack_version_3_7_0 and install it as follows:
   1. Extract it and go inside. `cp make.inc.example to make.inc`
   2. Then do `make blaslib`
   3. Then `make all`
   4. _ERROR_TIP:_ If you get error “Makefile:469: recipe for target 'znep.out' failed”, try the following:
      1. `ulimit -u unlimited`
      2. `ulimit -s unlimited`
      3. `sudo make all`
      4. It worked!

9. Untar VASP directories. Get into ~/build/VASP/Vasp_5.3.5/vasp.5.lib and edit the provided makefile.linux_ifc_P4. Change the flags, `FC = ifort; FFLAGS = -O1; FREE = -free` for Intel compilers
10. In general, you would like to use a vendor supplied BLAS and LAPACK, so remove the lapack_double.o part from the makefile.
11. Do `make -f makefile.linux_ifc_P4`  to build library, libdmy.a.
12. `export INCLUDE=/opt/intel/mkl/include/intel64:/opt/intel/openmpi-icc/include:/opt/intel/composer_xe_2013.1.117/compiler/include/intel64/:$INCLUDE`
13. Go into /home/mslab/build/VASP_Lit/Vasp_5.3.5 and make the following edits to makefile.linux_ifc_P4:
   1. Specify `MKLROOT=/opt/intel/mkl` and do other changes as required like path of `impi` include files, BLAS library, LAPACK library etc.
   2. `make -f makefile.linux_ifc_p4`
   3. In case you need to make again do `make -f makefile.linux_ifc_p4 clean` first and then `make`


   