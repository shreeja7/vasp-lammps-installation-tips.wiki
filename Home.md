# Installation steps and tricks for VASP, LAMMPS, Siesta etc.

I made this Wiki to list down some steps to install various Computational Materials Science codes. Since these instructions are taken from my learning notes (sometimes a couple of years old), all the steps might not work for latest versions. However, most steps are generic and should work unless the packages are drastically changed. 

I hope it helps anyone who is starting with these packages and facing problems with installation!

A small guide to this Wiki:
- [Pre-requisite installations to set up your system](#pre-requisite-installations)
   * [Install Intel® Parallel Studio XE Cluster Edition for Linux](#install-intel-parallel-studio-xe-cluster-edition-for-linux)
   * [Install OpenMPI with Intel C++ and Fortran compilers](#install-openmpi-with-intel-c-and-fortran-compilers)
- [Steps to install VASP]
   1. Install VASP with Wannier
   2. Install VASP with VTST


# Pre-requisite Installations

## Install Intel® Parallel Studio XE Cluster Edition for Linux

If you are a student in a university, you can download the latest Intel Parallel Studio for parallel Fortran and C++ compilers, MKL libraries etc for free. These are known to speed up programs a lot.

1. Register yourself and download the ~4 GB file from https://registrationcenter.intel.com/en/ 
2. Unpack it and enter it and then `sh install.sh`
3. Follow all directions, give the license number as mentioned in webpage/email you receive after registration and continue.
4. After it’s done, edit ~/.bashrc file or /etc/bash.bashrc (take a backup first) for all users and write this:  `export PATH=$PATH:/opt/intel/compilers_and_libraries_2017/linux/bin/intel64:/opt/intel/impi/2017.0.098/intel64/bin` (_TIP:_ Always do `source ~/.bashrc` everytime you make changes to .bashrc, for the changes to be effective in the same old terminal window. bashrc only loads when a new terminal is opened)
5.  Voila! Now you can access all ifort, icc, mpicc, mpiifort, bleh bleh bleh. ^_^


## Install OpenMPI with Intel C++ and Fortran compilers

We can continue using the mpi executables that come with the above Intel Parallel Studio, but I faced some issues initially while installing VASP solely with Intel MPI. So I switched over to using OpenMPI based mpi executables "wrapped" around the Intel Fortran and C++ compilers. (_Tip:_ mpiifort is an Intel Fortran based Intel MPI executable that comes prebuilt in the Studio, but mpifort is an OpenMPI compiler that can be wrapped around standard GNU Fortran or Intel compilers, as you wish )

1. For this to work, we need to install Intel Parallel Studio XE student edition which is free! It contains Intel compilers for C++ and fortran, icc and ifort. 
2. Download OpenMPI latest version from its website: [OpenMPI](https://www.open-mpi.org/software/ompi/v4.0/) and then do the following:
   1. We will install all OpenMPI based executables in a custom directory so as not to interfere with the built-in mpi executables and libraries in your Ubuntu. So `mkdir ~/build/openmpi-2.0.0-INTEL_17.0` (or any directory name of your choice)
   1. Untar the downloaded OpenMPI package, enter and do `./configure CC=icc CXX=icpc F77=ifort FC=ifort prefix=~/build/openmpi-2.0.0-INTEL_17.0`
   2. `sudo bash`
   3. `make`
   4. `make install` 
   5. _ERROR_TIPS:_ If you get ld: link failed Bad value error, just check if $LD_LIBRARY_PATH points to where the all the Intel lib files are. For ex - here it should be $LD_LIBRARY_PATH = /opt/intel/compilers_and_libraries_2017.1.132/linux/compiler/lib/intel64/:${LD_LIBRARY_PATH}
3. Finally we have to make the openMPI directories available for your bash. Therefore we include the following statements in the  ~/.bashrc:
> `source /opt/intel/compilers_and_libraries_2017.0.098/linux/bin/compilervars.sh intel64`<br/>
> `source /opt/intel/compilers_and_libraries_2017.0.098/linux/mpi/intel64/bin/mpivars.sh` <br/>
> `export INCLUDE=/opt/intel/mkl/include/intel64:/opt/intel/impi/2017.0.098/intel64/include:/opt/intel/compilers_and_libraries_2017.0.098/linux/compiler/include:$INCLUDE` <br/>
> `export OMPI_F77=ifort` <br/>
> `export OMPI_FC=ifort` <br/>
> `export LD_LIBRARY_PATH=~/build/openmpi-2.0.0-INTEL_17.0/lib:$LD_LIBRARY_PATH` <br/>
> `export MANPATH=$MANPATH:~/build/openmpi-2.0.0-INTEL_17.0/share/man` <br/>
> `export INFOPATH=$INFOPATH:~/build/openmpi-2.0.0-INTEL_17.0/share/man` <br/>
> `export I_MPI_CC=icc` <br/>
> `export I_MPI_CXX=icpc` <br/>
> `export I_MPI_F77=ifort` <br/>
> `export I_MPI_F90=ifort` <br/>

4. Also to change the compiler wrappers for mpicc, mpiifort, etc:
   1. Refer to: http://stackoverflow.com/questions/3353119/how-to-force-openmpi-to-use-gcc-instead-of-icc-is-recompiling-openmpi-necessary and https://www.open-mpi.org/faq/?category=mpi-apps#override-wrappers-after-v1.0 
   2. Do `more /usr/share/openmpi/mpicc-wrapper-data.txt` to find out current compiler. Note if compiler=gcc. 
   3. To change this we need to do something like:  `export OMPI_CC=icc` and so on. (But this should not be a problem if  Steps 1 - 3 work fine.)


_TIP_: I always try to install any new packages and software in a custom directory in my home directory, named as "build". So, all packages henceforth will be unpacked and made in this "build" directory.

# **Steps to install VASP**

There was a lot of trial and error and learning involved to arrive at the perfect makefile for VASP! Below are the steps I followed along with some important error solving tips. **The final [makefile](https://github.com/shreeja7/vasp-installation-etc/blob/master/makefile.VASP5.3.linux_ifc_P4-2019) for my system is attached in the repo for reference.**

1. Intel compiler suite and OpenMPI should have been installed (Refer to [Prerequisite-installations]( https://github.com/shreeja7/vasp-installation-etc/wiki/) in this document)
2. Do `source /opt/intel/compilers_and_libraries_2017.0.098/linux/bin/compilervars.sh intel64` if not done earlier.
3. `sudo apt-get install build-essential libfftw*`
4.  `sudo apt-get install liblapack-dev liblapack3 libopenblas-base libopenblas-dev` to install/update the system libraries. You should use the BLAS and SCALAPACK libraries that come within the Intel Studio. Search the libmkl libraries in the Intel installation directory (something like /opt/intel/compilers_and_libraries_2017.0.098/linux/mkl/lib/intel64/) and make sure they are there. Otherwise, if you want to use libraries from other source, follow the below steps: 
   * Download OpenBLAS from http://www.openblas.net/
      1. Enter folder: `make FC=gfortran CC=gcc USE_THREAD=0 TARGET=SANDYBRIDGE`  (no space before sandybridge, mind you)
      2. Library libopenblas_sandybridge-r0.2.18.a is created in /home/shreeja/build/OpenBLAS-0.2.18
      3. Then you can do `make PREFIX=/home/shreeja/build/OpenBLAS-0.2.19 install`

   * Download ScaLAPACK from http://www.netlib.org/scalapack/ tarball and install it as follows:
      1. Extract and go inside. Copy SLmake.inc.example to SLmake.inc and make following edits in it:
         1. `BLASLIB       = -L/home/shreeja/build/OpenBLAS-0.2.19/lib -lopenblas`
         2. `LAPACKLIB     = $(BLASLIB)`
         3. Then `make`
         4. If you get libopenblas (or some library) not found, then you need to install these. Do `sudo apt-get install liblapack-dev liblapack3 libopenblas-base libopenblas-dev`. Then again `make`.
   * *Don’t know if it’s required* Download LAPACK from http://www.netlib.org/lapack/#_lapack_version_3_7_0 and install it as follows:
      1. Extract it and go inside. `cp make.inc.example to make.inc`
      2. Then do `make blaslib`
      3. Then `make all`
      4. _ERROR_TIP:_ If you get error “Makefile:469: recipe for target 'znep.out' failed”, try the following:
         1. `ulimit -u unlimited`
         2. `ulimit -s unlimited`
         3. `sudo make all`
         4. It worked!

5. Untar VASP directories. Get into ~/build/Vasp_5.3.5/vasp.5.lib and edit the provided makefile.linux_ifc_P4. Change the flags, `FC = ifort; FFLAGS = -O1; FREE = -free` for Intel compilers
6. In general, you would like to use a vendor supplied BLAS and LAPACK, so remove the lapack_double.o part from the makefile.
7. Do `make -f makefile.linux_ifc_P4`  to build library, libdmy.a.
8. Check that the environment variables, PATH, LD_LIBRARY_PATH, INCLUDE point towards Intel and OpenMPI libraries. If not do something like `export INCLUDE=/opt/intel/mkl/include/intel64:/opt/intel/openmpi-icc/include:/opt/intel/composer_xe_2013.1.117/compiler/include/intel64/:$INCLUDE`
9. After VASP library build, get into /home/shreeja/build/VASP_Lit/Vasp_5.3.5 and make the following edits to makefile.linux_ifc_P4:
   1. Specify `MKLROOT=/opt/intel/mkl` and do other changes as required like path of `impi` include files, BLAS library, LAPACK library etc.
   2. `make -f makefile.linux_ifc_p4`
   3. In case you need to make again do `make -f makefile.linux_ifc_p4 clean` first and then `make`
   4. _ERROR_TIP:_ If you get an error like “unrecognized file byterecl lowercase blah blah” for mpif90, then it is due to mpif90 being wrapped over gfortran instead of ifort. To change this, toggle to Intel compilers by - `export OMPI_F77=ifort` and `export OMPI_FC=ifort` (Refer to [Prerequisite-installations]( https://github.com/shreeja7/vasp-installation-etc/wiki/)). To check, do `mpif90 --version`. It should show ifort for subsequent steps to work.
   5. _ERROR_TIP:_ If you get an error like “make: *** No rule to make target '/opt/intel/mkl/interfaces/fftw3xf/libfftw3xf_intel.a’”, go into /opt/intel/mkl/interfaces/fftw3xf and do `sudo -E env "PATH=$PATH" make libintel64 compiler=intel` or `make libintel64 compiler=intel` if you don't have sudo permissions. (PS: Don’t know if this is going to work. Fingers crossed) (Later: It works!)

The following steps are some hints to resolve errors during the make if you are writing the makefile from scratch. As a beginner, I started with trying to compile using Intel MPI but couldn't, so switched over to OpenMPI based. Skip these steps if you are using the makefile from the repo here.

1. _ERROR_TIP:_ If you get an error like “chi_base.F cannot compile: this module file was not generated by any release of this compiler”, it means some conflict with mpi compilation, wrappers blah blah etc. One workaround is to change the mpif90 in your makefile to mpiifort. :D Voila! chi_base.F compiles
2. _ERROR_TIP:_ If you get error like: “libmkl_blacs_openmpi_lp64.so: undefined reference to `ompi_mpi_comm_null'”, change -lmkl_blacs_openmpi_lp64 to -lmkl_blacs_intelmpi_lp64.
3. _ERROR_TIP:_ Next, I got a vague error as “recipe for target vasp failed” without telling what the error is. (Later: actually the error was right in front. It was “wannier_interpol.f90:(.text+0x0): multiple definition of `util._' wannier_interpol.o:wannier_interpol.f90:(.text+0x0): first defined here”). The multiple definition error was due to writing the same .o more than once in SOURCE. wannier_interpol.o was written twice. Smh
4. _TIP:_ Also in the FFLAGS use -shared_intel instead of -i_dynamic for ifort 17.0.0
5. Do `make -f makefile.linux_ifc_p4`
6. _ERROR_TIP_: OK, so it didn’t work. Tests ran fine, but on running MY program , I get “Fatal error in PMPI_Alltoallv: Other MPI error, error stack:”. I don’t know what it means even after scouring Google for answers. So, I am going to recompile VASP using OpenMPI compiler mpif90 instead of the Intel provided one. Modify PATH to 1st have openMPI/bin path. Changed -lmkl_blacs_intelmpi_lp64 back to -lmkl_blacs_openmpi_lp64. It works!

   There was a lot of trial and error and learning involved to arrive at the perfect makefile for VASP! Below are the steps I followed along with some important error solving tips. **The final [makefile](https://github.com/shreeja7/vasp-installation-etc/blob/master/makefile.VASP5.3.linux_ifc_P4-2019) for my system is attached in the repo for reference.**

1. Intel compiler suite and OpenMPI should have been installed (Refer to [Prerequisite-installations]( https://github.com/shreeja7/vasp-installation-etc/wiki/) in this document)
2. Do `source /opt/intel/compilers_and_libraries_2017.0.098/linux/bin/compilervars.sh intel64` if not done earlier.
3. `sudo apt-get install build-essential libfftw*`
4.  `sudo apt-get install liblapack-dev liblapack3 libopenblas-base libopenblas-dev` to install/update the system libraries. You should use the BLAS and SCALAPACK libraries that come within the Intel Studio. Search the libmkl libraries in the Intel installation directory (something like /opt/intel/compilers_and_libraries_2017.0.098/linux/mkl/lib/intel64/) and make sure they are there. Otherwise, if you want to use libraries from other source, follow the below steps: 
   * Download OpenBLAS from http://www.openblas.net/
      1. Enter folder: `make FC=gfortran CC=gcc USE_THREAD=0 TARGET=SANDYBRIDGE`  (no space before sandybridge, mind you)
      2. Library libopenblas_sandybridge-r0.2.18.a is created in /home/shreeja/build/OpenBLAS-0.2.18
      3. Then you can do `make PREFIX=/home/shreeja/build/OpenBLAS-0.2.19 install`

   * Download ScaLAPACK from http://www.netlib.org/scalapack/ tarball and install it as follows:
      1. Extract and go inside. Copy SLmake.inc.example to SLmake.inc and make following edits in it:
         1. `BLASLIB       = -L/home/shreeja/build/OpenBLAS-0.2.19/lib -lopenblas`
         2. `LAPACKLIB     = $(BLASLIB)`
         3. Then `make`
         4. If you get libopenblas (or some library) not found, then you need to install these. Do `sudo apt-get install liblapack-dev liblapack3 libopenblas-base libopenblas-dev`. Then again `make`.
   * *Don’t know if it’s required* Download LAPACK from http://www.netlib.org/lapack/#_lapack_version_3_7_0 and install it as follows:
      1. Extract it and go inside. `cp make.inc.example to make.inc`
      2. Then do `make blaslib`
      3. Then `make all`
      4. _ERROR_TIP:_ If you get error “Makefile:469: recipe for target 'znep.out' failed”, try the following:
         1. `ulimit -u unlimited`
         2. `ulimit -s unlimited`
         3. `sudo make all`
         4. It worked!

5. Untar VASP directories. Get into ~/build/Vasp_5.3.5/vasp.5.lib and edit the provided makefile.linux_ifc_P4. Change the flags, `FC = ifort; FFLAGS = -O1; FREE = -free` for Intel compilers
6. In general, you would like to use a vendor supplied BLAS and LAPACK, so remove the lapack_double.o part from the makefile.
7. Do `make -f makefile.linux_ifc_P4`  to build library, libdmy.a.
8. Check that the environment variables, PATH, LD_LIBRARY_PATH, INCLUDE point towards Intel and OpenMPI libraries. If not do something like `export INCLUDE=/opt/intel/mkl/include/intel64:/opt/intel/openmpi-icc/include:/opt/intel/composer_xe_2013.1.117/compiler/include/intel64/:$INCLUDE`
9. After VASP library build, get into /home/shreeja/build/VASP_Lit/Vasp_5.3.5 and make the following edits to makefile.linux_ifc_P4:
   1. Specify `MKLROOT=/opt/intel/mkl` and do other changes as required like path of `impi` include files, BLAS library, LAPACK library etc.
   2. `make -f makefile.linux_ifc_p4`
   3. In case you need to make again do `make -f makefile.linux_ifc_p4 clean` first and then `make`
   4. _ERROR_TIP:_ If you get an error like “unrecognized file byterecl lowercase blah blah” for mpif90, then it is due to mpif90 being wrapped over gfortran instead of ifort. To change this, toggle to Intel compilers by - `export OMPI_F77=ifort` and `export OMPI_FC=ifort` (Refer to [Prerequisite-installations]( https://github.com/shreeja7/vasp-installation-etc/wiki/)). To check, do `mpif90 --version`. It should show ifort for subsequent steps to work.
   5. _ERROR_TIP:_ If you get an error like “make: *** No rule to make target '/opt/intel/mkl/interfaces/fftw3xf/libfftw3xf_intel.a’”, go into /opt/intel/mkl/interfaces/fftw3xf and do `sudo -E env "PATH=$PATH" make libintel64 compiler=intel` or `make libintel64 compiler=intel` if you don't have sudo permissions. (PS: Don’t know if this is going to work. Fingers crossed) (Later: It works!)

The following steps are some hints to resolve errors during the make if you are writing the makefile from scratch. As a beginner, I started with trying to compile using Intel MPI but couldn't, so switched over to OpenMPI based. Skip these steps if you are using the makefile from the repo here.

1. _ERROR_TIP:_ If you get an error like “chi_base.F cannot compile: this module file was not generated by any release of this compiler”, it means some conflict with mpi compilation, wrappers blah blah etc. One workaround is to change the mpif90 in your makefile to mpiifort. :D Voila! chi_base.F compiles
2. _ERROR_TIP:_ If you get error like: “libmkl_blacs_openmpi_lp64.so: undefined reference to `ompi_mpi_comm_null'”, change -lmkl_blacs_openmpi_lp64 to -lmkl_blacs_intelmpi_lp64.
3. _ERROR_TIP:_ Next, I got a vague error as “recipe for target vasp failed” without telling what the error is. (Later: actually the error was right in front. It was “wannier_interpol.f90:(.text+0x0): multiple definition of `util._' wannier_interpol.o:wannier_interpol.f90:(.text+0x0): first defined here”). The multiple definition error was due to writing the same .o more than once in SOURCE. wannier_interpol.o was written twice. Smh
4. _TIP:_ Also in the FFLAGS use -shared_intel instead of -i_dynamic for ifort 17.0.0
5. Do `make -f makefile.linux_ifc_p4`
6. _ERROR_TIP_: OK, so it didn’t work. Tests ran fine, but on running MY program , I get “Fatal error in PMPI_Alltoallv: Other MPI error, error stack:”. I don’t know what it means even after scouring Google for answers. So, I am going to recompile VASP using OpenMPI compiler mpif90 instead of the Intel provided one. Modify PATH to 1st have openMPI/bin path. Changed -lmkl_blacs_intelmpi_lp64 back to -lmkl_blacs_openmpi_lp64. It works!

   

## **Install VASP with Wannier**
1.	Download Wannier90 from  http://www.wannier.org/download.html
2.	Extract and enter.
3.	`cp ./config/make.sys.ifort ./make.sys` (replace "sys" with "inc" for wannier90-2.1)
4.	Edit ./make.sys to include the following: 
 >  `F90 = ifort` <br/>
>    `COMMS=mpi` <br/>
>`MPIF90=mpiifort`<br/>
>`LIBDIR=/opt/intel/mkl/lib/intel64` (wherever your Intel mkl libraries are) <br/>
>`LIBS   =  -L$(LIBDIR) -lmkl_core -lmkl_intel_lp64 -lmkl_sequential -lpthread`<br/>
5. Then do `make wannier lib test w90vdw w90pov` Done!
6. Go back to the directory where you have installed VASP and modify the winning makefile :
	Add option `-DVASP2WANNIER90` to the line "CPP ="  
	Add `/home/mslab/build/wannier90-2.0.1/libwannier.a` as library destination to the line `LIB  = -L../vasp.5.lib -ldmy  ../vasp.5.lib/linpack_double.o $(LAPACK) $(BLAS)`
8.	Recompile VASP. It works! Wannier90 is installed

  
## **Install VASP with VTST**  
1. Download codes from http://theory.cm.utexas.edu/vtsttools/download.html and extract it in build  
2.	Change the main.F file in vasp folder:
	> `CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &  
	     TSIF,LATT_CUR%A,LATT_CUR%B,IO%IU6) <br/>
	(Argument TSIF is the new addition here)
3.	Copy contents of VTST code to Vasp folder. It will replace chain.F file. Accept the replacement
4.	Then in winning makefile type these before `chain.o`:  
	`bfgs.o dynmat.o  instanton.o  lbfgs.o sd.o cg.o dimer.o bbm.o fire.o lanczos.o neb.o  qm.o opt.o`
5.	Then do a clean recompiling of vasp (for ex- `make distclean` and then `make -f makefile.linux_ifcP4`)
6.	Yay! VTST also good.
7.	But remember to do `ulimit -u unlimited` and `ulimit -s unlimited` before running VASP to avoid SISEGV segmentation faults. Oh, and also, I found the golden rule ----- “always use <1 core/atom”!
8.	^_^





