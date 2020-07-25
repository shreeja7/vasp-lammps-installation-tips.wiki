I made this Wiki to list down the steps to install various popular Computational Materials Science codes, mostly DFT and MD. Since these instructions are taken from my learning notes (sometimes a couple of years old), all the steps might not work for latest versions. Also, notice how most of my issues were around which compiler the MPI uses and pointing to the correct libraries (I learnt it all on the fly, so things might sound repetitive). However, most steps are generic and should work unless the packages are drastically changed. 

I hope it helps anyone who is starting with these packages and facing problems with installation!

A small guide to this Wiki:
- [Pre-requisite installations to set up your system](#pre-requisite-installations)
   * [Install Intel® Parallel Studio XE Cluster Edition for Linux](#install-intel-parallel-studio-xe-cluster-edition-for-linux)
   * [Install OpenMPI with Intel C++ and Fortran compilers](#install-openmpi-with-intel-c-and-fortran-compilers)
- [Steps to install VASP](#steps-to-install-vasp)
   * [Install VASP with Wannier](#install-vasp-with-wannier)
   * [Install VASP with VTST](#install-vasp-with-vtst)
- [Steps to install LAMMPS](#steps-to-install-lammps)
   * [Linux](#linux)
   * [Windows](#windows)
     + [Steps to install Cygwin in Windows (obviously)](#steps-to-install-cygwin-in-windows-obviously)
- [Steps to install Siesta with tbtrans](#steps-to-install-siesta)
   * [Install parallel tbtrans with netcdf support](#install-parallel-tbtrans-with-netcdf-support)
- [Steps to install Quantum Espresso](#steps-to-install-quantum-espresso-old-version)
- [Steps to install Abinit](#steps-to-install-abinit)
- [Steps to install Gollum-2](#steps-to-install-gollum-2)
- [Steps to install conda and pymatgen](#steps-to-install-conda-and-pymatgen)
- [Steps to install Pymatgen (Python Materials Genomics) using python3.5](#steps-to-install-pymatgen-python-materials-genomics-using-python35)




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
```
 source /opt/intel/compilers_and_libraries_2017.0.098/linux/bin/compilervars.sh intel64
 source /opt/intel/compilers_and_libraries_2017.0.098/linux/mpi/intel64/bin/mpivars.sh 
 export INCLUDE=/opt/intel/mkl/include/intel64:/opt/intel/impi/2017.0.098/intel64/include:/opt/intel/compilers_and_libraries_2017.0.098/linux/compiler/include:$INCLUDE 
 export OMPI_F77=ifort 
 export OMPI_FC=ifort 
 export LD_LIBRARY_PATH=~/build/openmpi-2.0.0-INTEL_17.0/lib:$LD_LIBRARY_PATH 
 export MANPATH=$MANPATH:~/build/openmpi-2.0.0-INTEL_17.0/share/man 
 export INFOPATH=$INFOPATH:~/build/openmpi-2.0.0-INTEL_17.0/share/man 
 export I_MPI_CC=icc 
 export I_MPI_CXX=icpc 
 export I_MPI_F77=ifort 
 export I_MPI_F90=ifort 
```

4. Also to change the compiler wrappers for mpicc, mpiifort, etc:
   1. Refer to: http://stackoverflow.com/questions/3353119/how-to-force-openmpi-to-use-gcc-instead-of-icc-is-recompiling-openmpi-necessary and https://www.open-mpi.org/faq/?category=mpi-apps#override-wrappers-after-v1.0 
   2. Do `more /usr/share/openmpi/mpicc-wrapper-data.txt` to find out current compiler. Note if compiler=gcc. 
   3. To change this we need to do something like:  `export OMPI_CC=icc` and so on. (But this should not be a problem if  Steps 1 - 3 work fine.)


_TIP_: I always try to install any new packages and software in a custom directory in my home directory, named as "build". So, all packages henceforth will be unpacked and made in this "build" directory.

# Steps to install VASP

There was a lot of trial and error and learning involved to arrive at the perfect makefile for VASP! Below are the steps I followed along with some important error solving tips. **The final [makefile](https://github.com/shreeja7/vasp-installation-etc/blob/master/makefile.VASP5.3.linux_ifc_P4-2019) for my system is attached in the repo for reference.**

1. Intel compiler suite and OpenMPI should have been installed (Refer to [Prerequisite-installations](#pre-requisite-installations) in this document)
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
   4. _ERROR_TIP:_ If you get an error like “unrecognized file byterecl lowercase blah blah” for mpif90, then it is due to mpif90 being wrapped over gfortran instead of ifort. To change this, toggle to Intel compilers by - `export OMPI_F77=ifort` and `export OMPI_FC=ifort` (Refer to [Prerequisite-installations](#pre-requisite-installations)). To check, do `mpif90 --version`. It should show ifort for subsequent steps to work.
   5. _ERROR_TIP:_ If you get an error like “make: *** No rule to make target '/opt/intel/mkl/interfaces/fftw3xf/libfftw3xf_intel.a’”, go into /opt/intel/mkl/interfaces/fftw3xf and do `sudo -E env "PATH=$PATH" make libintel64 compiler=intel` or `make libintel64 compiler=intel` if you don't have sudo permissions. (PS: Don’t know if this is going to work. Fingers crossed) (Later: It works!)

The following steps are some hints to resolve errors during the make if you are writing the makefile from scratch. As a beginner, I started with trying to compile using Intel MPI but couldn't, so switched over to OpenMPI based. Skip these steps if you are using the makefile from the repo here.

1. _ERROR_TIP:_ If you get an error like “chi_base.F cannot compile: this module file was not generated by any release of this compiler”, it means some conflict with mpi compilation, wrappers blah blah etc. One workaround is to change the mpif90 in your makefile to mpiifort. :D Voila! chi_base.F compiles
2. _ERROR_TIP:_ If you get error like: “libmkl_blacs_openmpi_lp64.so: undefined reference to `ompi_mpi_comm_null'”, change -lmkl_blacs_openmpi_lp64 to -lmkl_blacs_intelmpi_lp64.
3. _ERROR_TIP:_ Next, I got a vague error as “recipe for target vasp failed” without telling what the error is. (Later: actually the error was right in front. It was “wannier_interpol.f90:(.text+0x0): multiple definition of `util._' wannier_interpol.o:wannier_interpol.f90:(.text+0x0): first defined here”). The multiple definition error was due to writing the same .o more than once in SOURCE. wannier_interpol.o was written twice. Smh
4. _TIP:_ Also in the FFLAGS use -shared_intel instead of -i_dynamic for ifort 17.0.0
5. Do `make -f makefile.linux_ifc_p4`
6. _ERROR_TIP_: OK, so it didn’t work. Tests ran fine, but on running MY program , I get “Fatal error in PMPI_Alltoallv: Other MPI error, error stack:”. I don’t know what it means even after scouring Google for answers. So, I am going to recompile VASP using OpenMPI compiler mpif90 instead of the Intel provided one. Modify PATH to 1st have openMPI/bin path. Changed -lmkl_blacs_intelmpi_lp64 back to -lmkl_blacs_openmpi_lp64. It works!

   There was a lot of trial and error and learning involved to arrive at the perfect makefile for VASP! Below are the steps I followed along with some important error solving tips. **The final [makefile](https://github.com/shreeja7/vasp-installation-etc/blob/master/makefile.VASP5.3.linux_ifc_P4-2019) for my system is attached in the repo for reference.**

1. Intel compiler suite and OpenMPI should have been installed (Refer to [Prerequisite-installations](#pre-requisite-installations)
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
   4. _ERROR_TIP:_ If you get an error like “unrecognized file byterecl lowercase blah blah” for mpif90, then it is due to mpif90 being wrapped over gfortran instead of ifort. To change this, toggle to Intel compilers by - `export OMPI_F77=ifort` and `export OMPI_FC=ifort` (Refer to [Prerequisite-installations](#pre-requisite-installations). To check, do `mpif90 --version`. It should show ifort for subsequent steps to work.
   5. _ERROR_TIP:_ If you get an error like “make: *** No rule to make target '/opt/intel/mkl/interfaces/fftw3xf/libfftw3xf_intel.a’”, go into /opt/intel/mkl/interfaces/fftw3xf and do `sudo -E env "PATH=$PATH" make libintel64 compiler=intel` or `make libintel64 compiler=intel` if you don't have sudo permissions. (PS: Don’t know if this is going to work. Fingers crossed) (Later: It works!)

The following steps are some hints to resolve errors during the make if you are writing the makefile from scratch. As a beginner, I started with trying to compile using Intel MPI but couldn't, so switched over to OpenMPI based. Skip these steps if you are using the makefile from the repo here.

1. _ERROR_TIP:_ If you get an error like “chi_base.F cannot compile: this module file was not generated by any release of this compiler”, it means some conflict with mpi compilation, wrappers blah blah etc. One workaround is to change the mpif90 in your makefile to mpiifort. :D Voila! chi_base.F compiles
2. _ERROR_TIP:_ If you get error like: “libmkl_blacs_openmpi_lp64.so: undefined reference to `ompi_mpi_comm_null'”, change -lmkl_blacs_openmpi_lp64 to -lmkl_blacs_intelmpi_lp64.
3. _ERROR_TIP:_ Next, I got a vague error as “recipe for target vasp failed” without telling what the error is. (Later: actually the error was right in front. It was “wannier_interpol.f90:(.text+0x0): multiple definition of `util._' wannier_interpol.o:wannier_interpol.f90:(.text+0x0): first defined here”). The multiple definition error was due to writing the same .o more than once in SOURCE. wannier_interpol.o was written twice. Smh
4. _TIP:_ Also in the FFLAGS use -shared_intel instead of -i_dynamic for ifort 17.0.0
5. Do `make -f makefile.linux_ifc_p4`
6. _ERROR_TIP_: OK, so it didn’t work. Tests ran fine, but on running MY program , I get “Fatal error in PMPI_Alltoallv: Other MPI error, error stack:”. I don’t know what it means even after scouring Google for answers. So, I am going to recompile VASP using OpenMPI compiler mpif90 instead of the Intel provided one. Modify PATH to 1st have openMPI/bin path. Changed -lmkl_blacs_intelmpi_lp64 back to -lmkl_blacs_openmpi_lp64. It works!

   

## Install VASP with Wannier
1.	Download Wannier90 from  http://www.wannier.org/download.html
2.	Extract and enter.
3.	`cp ./config/make.sys.ifort ./make.sys` (replace "sys" with "inc" for wannier90-2.1)
4.	Edit ./make.sys to include the following: 
```
   F90 = ifort 
    COMMS=mpi 
MPIF90=mpiifort
LIBDIR=/opt/intel/mkl/lib/intel64 (wherever your Intel mkl libraries are) 
LIBS   =  -L$(LIBDIR) -lmkl_core -lmkl_intel_lp64 -lmkl_sequential -lpthread
```
5. Then do `make wannier lib test w90vdw w90pov` Done!
6. Go back to the directory where you have installed VASP and modify the winning makefile :
	Add option `-DVASP2WANNIER90` to the line "CPP ="  
	Add `/home/mslab/build/wannier90-2.0.1/libwannier.a` as library destination to the line `LIB  = -L../vasp.5.lib -ldmy  ../vasp.5.lib/linpack_double.o $(LAPACK) $(BLAS)`
8.	Recompile VASP. It works! Wannier90 is installed

  
## Install VASP with VTST 
1. Download codes from http://theory.cm.utexas.edu/vtsttools/download.html and extract it in build  
2.	Change the main.F file in vasp folder:
```
	CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &  
	     TSIF,LATT_CUR%A,LATT_CUR%B,IO%IU6) 
```
	(Argument TSIF is the new addition here)
3.	Copy contents of VTST code to Vasp folder. It will replace chain.F file. Accept the replacement
4.	Then in winning makefile type these before `chain.o`:  
	`bfgs.o dynmat.o  instanton.o  lbfgs.o sd.o cg.o dimer.o bbm.o fire.o lanczos.o neb.o  qm.o opt.o`
5.	Then do a clean recompiling of vasp (for ex- `make distclean` and then `make -f makefile.linux_ifcP4`)
6.	Yay! VTST also good.
7.	But remember to do `ulimit -u unlimited` and `ulimit -s unlimited` before running VASP to avoid SISEGV segmentation faults. Oh, and also, I found the golden rule ----- “always use <1 core/atom”!
8.	^_^

# Steps to install Quantum Espresso (old version)

1. Download QE version 5.4.0 (espresso-5.4.0.tar.gz) from: https://www.quantum-espresso.org/download
```
$ sudo apt-get install liblapack-dev fftw-dev build-essential fftw3-dev gfortran
$ cd ~/build/espresso-5.4.0
$ ./configure
$ make all 
```
2. (Psst, don’t be lazy and `make -j12 all`. It doesn’t work).
3. For additional programs, we do `$ make w90`, `$ make plumed` etc as necessary.
4. Go into PW/examples and run `$ ./run_all_examples` to test your installation
5. All the executables are kept in the ~/build/espresso-5.4.0/bin folder.
6. Voila! Use any of the executables for your work. ^_^

# Steps to install LAMMPS
## Linux
1.	Download tarball lammps-stable.tar.gz from http://lammps.sandia.gov/download.html
2.	Extract it into ~/build
3.	Go into lammps-30Jul16/src and then do `$ make mpi` for simple parallel installation.
4.	Executable lmp_mpi is created. Put this in PATH and use it!
5.	Voila! ^_^
6.	New Prob: If your lmp_mpi is nicely compiled but when you try to run parallel programs using “mpirun -np lmp_mpi -in in.test”, you get multiple “LAMMPS (30 Jul 2016) ERROR: Specified processors != physical processors (../comm.cpp:329)”. It means the mpicxx compiler wrapper is different than the lmp_mpi compiler wrapper. Like in this case, mpicxx is from openmpi but lmp_mpi takes libraries from IntelMPI. So, we have to change the MPI Library destination in the mpi makefile. Edit MPI Library destination: MPI_PATH = -L/home/build/openmpi-2.0.0-INTEL_17.0/lib/
7.	Also, Intel MPI wrappers for both mpicxx and lmp_mpi run OK for older Intel versions. In newer versions complex MPI_blah_blah errors are coming. So better switch to openmpi libraries for LAMMPS
8.	^_^
9.	To install a new package like USER-MISC, do: `$ sudo make yes-user-misc`
10.	Then redo `$sudo make mpi`
11.	BUT you run into 1001 problems. If you point MPI_PATH to the openmpi libraries as in step 6, you always get this error during compilation  “libmpi.so: undefined reference to `__intel_sse2_strdup`”. According to intel, this is due to conflicting version of intel compilers (something to do with icc ifort being of different versions. But we are not using ifort in LAMMPS at all!). Also this error starts with a warning: libimf.so not found. So to point to libimf. 
12.	Compiler mpicc linkflags can be found from `$ mpicc --showme:link` (output: `-pthread -Wl,-rpath -Wl,/home/mslab/build/openmpi-2.0.1-INTEL_17.0/lib -Wl,--enable-new-dtags -L/home/mslab/build/openmpi-2.0.1-INTEL_17.0/lib -lmpi`). Then edit `LINKFLAGS =	-g -O -pthread -Wl,-rpath -Wl, /opt/intel/compilers_and_libraries_2017.1.132/linux/compiler/lib/intel64/ -Wl,--enable-new-dtags -L/home/mslab/build/openmpi-2.0.1-intel-latest/lib -lmpi`
13.	Note that there is a link to intel compiler libraries instead of openmpi libraries to point to libimf.so etc.
14.	Now do `$ sudo make clean-mpi` and `$ sudo make -j12 mpi`. No errors!
15.	Your suffering does not end here. No guarantee that the executable runs without errors. So TEST!
16.	If you get this error on running: lmp_mpi: error while loading shared libraries: libmpi.so.20: cannot open shared object file: No such file or directory, add the libmpi.so.20 destination to your LD_LIBRARY_PATH variable in ~/.bashrc. Do $source ~/.bashrc
17.	Saved the working Makefile as ‘Makefile.lmp_mpi.openmpiWithIntelCompilersWORKING’
18.	Update on 15.07.2019: Example makefiles are available in src/MAKE/MACHINES. We can copy one of them and edit accordingly. Or better still, take src/MAKE/Makefile.mpi and do the above edits and then do `$make mpi`.
19.	TIP: Install these packages for most work (you can check using `make pi`). `$ make yes-MANYBODY yes-misc yes-molecule yes-user-misc yes-kspace yes-user-phonon`:
```
Installed YES: package KSPACE
Installed YES: package MANYBODY
Installed YES: package MISC
Installed YES: package MOLECULE
Installed YES: package USER-MISC
Installed YES: package USER-PHONON
```

## Windows
1.	First install MPICH2:
1.	Refer http://swash.sourceforge.net/online_doc/swashimp/node9.html
2.	Download ver 1.4.1p1 from http://www.mpich.org/static/downloads/1.4.1p1/
3.	On double-click, it might ask to 1st install .NET framework ver 2.0.50727. So go to website http://download.microsoft.com/download/7/0/3/703455ee-a747-4cc8-bd3e-98a615c3aedb/dotNetFx35setup.exe and download and install it. It will install via Windows Features.
4.	Install it as you usually do. Note the secret passphrase. Here its “behappy”. **REMEMEBER to do it for Everyone**. Finish.
5.	Add C:/Program Files/MPICH2/bin to PATH environment variable so that the 2 executables, smpd and mpiexec are recognizable.
6.	Then do:
```
smpd -install
mpiexec -remove
mpiexec -register (Enter the account username and password)
mpiexec -validate (Should come as SUCCESS)
smpd -status (Should come as: smpd running on IIT)
```
2.	Then refer: http://rpm.lammps.org/windows.html to download and install LAMMPS-64 bit
3.	lmp_mpi executable is created in Program Files/LAMMPS/bin folder.
4.	For parallel execution use > `mpiexec -np # lmp_mpi ...`
5.	Also you should probably do > `set OMP_NUM_THREADS=4` (or any other number I guess)
6.	Voila! ^_^
7.	Checkout “Steps to install Cygwin” for a different way.

### Steps to install Cygwin in Windows (obviously):
1.	Download cygwin and install by following Next>Next>...
2.	Change name of your home directory by doing:
```
mkdir /home/bob
echo "export HOME=/home/bob" >>.bashrc
echo "export HOME=/home/bob" >>.bash_profile
cp .bashrc .bash_profile /home/bob
echo "cd" >>.bashrc
```

# Steps to install Siesta:
1.	Download tarball from https://launchpad.net/siesta
2.	Go into siesta-4.1-b2/Obj and do $ sh ../Src/obj_setup.sh
3.	We have to first install lapack, blas and scalapack by doing the following:
1.	Follow steps no. 6 & 7 of “Steps to install VASP” (But Intel compilers already have their own lapack blas etc. So probably skip this step. Umm depends)
4.	Do `$ cp intel.make arch.make`
5.	Add the following lines in arch.make:
```
FC = mpifort
FPPFLAGS = -DMPI -DFC_HAVE_FLUSH -DFC_HAVE_ABORT
BLAS_LIBS = -L$(MKLROOT)/lib/intel64/ -lmkl_core -lmkl_intel_lp64 -lmkl_sequential
LAPACK_LIBS = -L$(MKLROOT)/lib/intel64/ -lmkl_lapack95_lp64
BLACS_LIBS = -L$(MKLROOT)/lib/intel64/libmkl_blacs_openmpi_lp64.a
SCALAPACK_LIBS = -L$(MKLROOT)/lib/intel64/libmkl_scalapack_lp64
MPI_LIBS = -L/home/mslab05/build/openmpi-2.0.0-INTEL/lib
LIBS = $(BLAS_LIBS) $(LAPACK_LIBS) $(MPI_LIBS)
```
Also comment out COMP_LIBS
6.	Then do `$ make`
7.	If you get “fdf.F90(502): error #7002: Error in opening the compiled module file” error, add the following lines as well:
```
MPI_INTERFACE = libmpi_f90.a
MPI_INCLUDE = -I/home/mslab/build/openmpi-3.0.0-intel/include/
```
8.	Most probably, no make errors will show up. But, it is to give you a sense of false security. Notice that the siesta executable does not work at all on example h2o. :(
9.	Means do a `make clean` and change the arch.make and try your luck again.
10.	After thousands, no millions of attempts finally got the example h2o.fdf to run in parallel.
11.	If you get error “Intel MKL FATAL ERROR: Cannot load symbol MKLMPI_Get_wrappers.”, put all your Intel mkl libraries within “-Wl,-Bstatic -Wl,--start-group and -Wl,--end-group -Wl,-Bdynamic”
12.	Mention BLAS, BLACS, LAPACK, SCALAPACK library addresses as those from Intel MKL. Take MPI libraries from the local OpenMPI-INTEL installation.
13.	If error is “libmpi.so: undefined reference to MPIR_CommGetAttr_Fort”, it means the mpi compiler used to complie siesta is not the same as the ones specified in the MPI_LIBS values. Here, I had taken mpiifort (Intel MPI) but pointing to 
openmpi libraries. Change mpiifort to mpifort.
14.	If you get error “intel64/libmkl_intel_thread.a(dlaeh2_par.o): In function `mkl_lapack_dlaeh2': dlaeh2_omp_gen.f:(.text+0xa1): undefined reference to `__kmpc_global_thread_num'”. Add `-liomp5 -lpthread` at the end of `LIBS` in arch.make. Like this, `LIBS = -Wl,-Bstatic -Wl,--start-group $(BLAS_LIBS) $(SCALAPACK_LIBS) $(BLACS_LIBS) $(LAPACK_LIBS) -Wl,--end-group -Wl,-Bdynamic $(MPI_LIBS) -qopenmp -liomp5 -lpthread`. I think this needs to be done for old intel compilers (v2013) because it works fine without `liomp5` and `lpthread` in the newer versions (2017-2019).
15.	Now, parallel siesta works but encounters a segmentation fault: libpthread-2.23.s  00002B9482D46390  Unknown        Unknown  Unknown
libmpi.so.20.0.0   00002B9481D8E065  MPI_Comm_size. *Changed the BLACS_LIBS form intelmpi based to openmpi based. It works now!* All of this is mainly due to a conflict between Intel MPI & Open MPI. 
16.	Naming the working makefile as: arch.make.basic.WORKS
17.	If you get undefined reference to ‘indxg2p’, means Intel scalapack libraries are iffy. Change the above variables to point to standard libraries:
```
MPI_INTERFACE = libmpi_f90.a
MPI_INCLUDE = -I/home/mslab/build/openmpi-2.0.0-INTEL_17.0/include/
FPPFLAGS = -DMPI -DFC_HAVE_FLUSH -DFC_HAVE_ABORT
BLAS_LIBS = -L$(MKLROOT)/lib/intel64/ -lmkl_core -lmkl_intel_lp64 -lm -lmkl_intel_thread -lmkl_sequential  
LAPACK_LIBS = -L$(MKLROOT)/lib/intel64/ -lmkl_lapack95_lp64 
BLACS_LIBS = -L$(MKLROOT)/lib/intel64/ -lmkl_blacs_openmpi_lp64 
SCALAPACK_LIBS = -L$(MKLROOT)/lib/intel64/ -lmkl_scalapack_lp64
MPI_LIBS = -L/home/mslab/build/openmpi-2.0.0-INTEL_17.0/lib -lmpi
LIBS = -Wl,-Bstatic -Wl,--start-group $(BLAS_LIBS) $(SCALAPACK_LIBS) $(BLACS_LIBS) $(LAPACK_LIBS) -Wl,--end-group -Wl,-Bdynamic $(MPI_LIBS) -qopenmp
#LIBS =  $(BLAS_LIBS) $(SCALAPACK_LIBS) $(BLACS_LIBS) $(LAPACK_LIBS)  $(MPI_LIBS) -qopenmp
```
## Install parallel tbtrans with netcdf support
1.	Install zlib, HDF5 with parallel I/O and finally NetCDF
2.	Note: Keep in mind the c and fortran compilers used to compile your computer’s mpi compiler. In my case mpicc, mpifort are the openMPI compilers built around Intel C and Fortran compilers (icc and ifort). We have to maintain this consistently throughout all the following makes.
3.	Ok, so this compilation is not easy at all. It differs from instance to instance. I am going to write down a few pointers during installation that one should look out for.
4.	Installation sequence to follow: zlib -> curl -> hdf5 -> NetCDF -> NetCDF Fortran -> tbtrans
5.	Every time you think you messed something up, do this: `make uninstall`, `make distclean`. Then recompile. Keep checking `config.log` for clues to what went wrong.
6.	First set the environment variables to Intel compilers:
```
export CC=mpicc
export CXX=mpicxx
export CFLAGS='-O3 -xHost -ip -no-prec-div -static-intel'
export CXXFLAGS='-O3 -xHost -ip -no-prec-div -static-intel'
export F77=mpifort
export FC=mpifort
export F90=mpifort
export FFLAGS='-O3 -xHost -ip -no-prec-div -static-intel'
export CPP='icc -E'
export CXXCPP='icpc -E'
CPPFLAGS='-I/home/shreeja/local/include -L/home/shreeja/local/lib'
LDFLAGS=’-L/home/shreeja/local/lib’
```
7.	### Install zlib
     1.	Download zlib from https://zlib.net/zlib-1.2.11.tar.gz
     2.	Untar using  `$ tar -xvzf zlib-1.2.3.tar.gz` and enter.
     3.	Do `$ ./configure --prefix=/home/shreeja/local/`
     4.	`$make install`
     5.	If it gives permission error, try sudo. But it might make programs like apt-get depend on libimf.so (provided by Intel). The workaround is to install zlib in a custom directory like /home/shreeja/local on which you can freely give permissions. -_-
8.	Install curl with zlib:
     1. Download from https://curl.haxx.se/download/curl-7.61.0.tar.gz
     2.	Extract and enter
     3.	`$ ./configure --with-zlib=/home/shreeja/local  --prefix=/home/shreeja/local/`
     4.	`$ make`
     5.	`$ make install`
     6.	Make sure libcurl library is present in /home/shreeja/local/lib after installation
9.	### Install HDF5 parallel:
     1.	Download hdf5-1.8.13. Untar and enter.
     2.	`./configure --enable-parallel --prefix=/home/shreeja/local/ --enable-fortran --disable-shared --enable-cxx --enable-fortran2003 --enable-unsupported --with-zlib=/home/shreeja/local`
     3.	Then `$ make`
     4.	`$ make check`
     5.	`$ make install`
     6.	Verify by checking `libhdf5.settings`. It should have Fortran and C compilers. `Parallel HDF5: yes, I/O filters (external): deflate(zlib),
10.	Install NetCDF-C with hdf5 and parallel enabled
     1.	Download NetCDF-C v4.6.1. Extract and enter
     2.	`./configure --enable-shared --enable-parallel-tests --disable-filter-testing --enable-dap --with-hdf5=/home/shreeja/local --prefix=/home/shreeja/local CPPFLAGS='-I/home/shreeja/local/include -L/home/shreeja/local/lib' LDFLAGS='-L/home/shreeja/local/lib'`
     3.	If you get configure error: z library not found, check libz.so is present in /home/shreeja/local/lib and make sure -L/home/shreeja/local/lib is passed to the compiler. I just added this line to CPPFLAGS variable because somehow setting LDFLAGS was not working. -_-
     4.	Then `$ make check`
     5.	Then `$ sudo make install`
     6.	If your parallel hdf5 is successfully compiled, you should see the following tags on doing `$ ./nc-config –all`
```
--has-nc4   -> yes
--has-hdf5  -> yes
--flibs     -> -L/home/shreeja/local/lib -lnetcdff -L/home/shreeja/local/lib -lnetcdf -lnetcdf -lnetcdf
 --has-f90   -> no
 --has-f03   -> yes
```
11.	There is a catch. The above options might not all appear in the first install. Only after installing netcdf-fortran it appears. 
12.	Install NetCDF-Fortran v4.4.4 parallel enabled
     1.	Download, extract and enter.
     2.	`./configure --prefix=/home/shreeja/local --enable-shared --enable-dap CPPFLAGS='-I/home/shreeja/local/include -L/home/shreeja/local/lib' LDFLAGS='-L/home/shreeja/local/lib'`
     3.	`$ make `
     4.	`$ make install`
     5.	Check `./nf-config` for following flags:
```
--has-f90   -> no
--has-f03   -> yes
--has-nc2   -> no
--has-nc4   -> yes
```
13.	Edit arch.make file in siesta/Obj/ and add following lines:
```
NETCDF_LIBS = -L/usr/local/lib -lnetcdff -lnetcdf -lhdf5_fortran -lhdf5_hl -lhdf5 -lz -lcurl
COMP_LIBS = libncdf.a
LIBS = -Wl,-Bstatic -Wl,--start-group $(BLAS_LIBS) $(SCALAPACK_LIBS) $(BLACS_LIBS) $(LAPACK_LIBS)  -Wl,--end-group -Wl,-Bdynamic $(MPI_LIBS) $(NETCDF_LIBS) $(COMP_LIBS) –qopenmp
NETCDF_ROOT = /home/nayakgroup/local
NETCDF_INCFLAGS = -I$(NETCDF_ROOT)/include
INCFLAGS= $(NETCDF_INCFLAGS)
atom.o: atom.F
	$(FC) -c $(FFLAGS_DEBUG) $(INCFLAGS) $(FPPFLAGS) $(FPPFLAGS_fixed_F) $< 
state_analysis.o: state_analysis.F
	$(FC) -c $(FFLAGS_DEBUG) $(INCFLAGS) $(FPPFLAGS) $(FPPFLAGS_fixed_F) $<
```
Add .c to list of .SUFFIXES:
14.	Get into siesta-4.1-b3/Util/TS/TBtrans and do `$ make tbtrans`
15.	If anything about `nc_***` symbol not recognized comes up, means netcdf install is not ok or INCLUDE flags are not set to correct location of netcdf header files. Go back and recompile EVERYTHING. Ughh!
16.	Finally done!
17.	Save this arch.make in the Obj directory. Saved it as `arch.make.FORTBTRANS`
18.	**Serial tbtrans takes 40000 seconds but the parallel version takes only 300 seconds!Yayy!**

# Steps to install Abinit
1.	Download Abinit from website. Untar it by tar -xvzf abinit-8.10.3.tar.gz
2.	`mkdir tmp` Enter it and `prefix="/data/EXTERNAL/mihir/build/abinit-dir"  CC="icc" CXX="cpp" FC="gfortran" enable_mpi="yes" enable_mpi_io="yes"  with_mpi_prefix="/data/EXTERNAL/mihir/build/openmpi-3.0.0-intelv17.0" with_linalg_flavor="mkl" with_linalg_incs="-I${MKLROOT}/include" with_linalg_libs="-L${MKLROOT}/lib/intel64 -Wl,--start-group  -lmkl_intel_lp64 -lmkl_sequential -lmkl_core -Wl,--end-group -lpthread -lm -ldl"`
3.	Check out `doc/build/config-examples/ubu_intel_17.0_openmpi.ac` for clues

# Steps to install Gollum-2
1.	Check if matlab runtime compiler is there. If not, install as instructed in https://in.mathworks.com/help/compiler/install-the-matlab-runtime.html#bvf6bih-4
2.	If MATLAB is installed in your system, check location of MCR runtime. Run matlab in terminal. At prompt type,  `>>mcrinstaller`. It shows the location of MCRInstaller: /usr/local/MATLAB/R2015b/toolbox/compiler/deploy/glnxa64/MCRInstaller.zip. I don’t know if we should install this (maybe it can tamper with existing MATLAB)
3.	So, download MATLAB MCR_R2017a from website. Unzip it. We will install this MCR in the local user account without sudo rights.
4.	Do `$ ./install -v -mode silent -agreeToLicense yes -destinationFolder /home/shreeja/`
5.	A new directory `/home/shreeja/v92` is created. This is the MCR root now. 
6.	Gollum executable is a standalone. We can directly run it. Do `$ ./run_gollum.sh /home/shreeja/v92`
7.	Edit `~/.bashrc` to include:
```
MCR_ROOT=/home/shreeja
XAPPLRESDIR=$MCR_ROOT/v92/X11/app-defaults
```
8.	But, changing the LD_LIBRARY_PATH variables as mentioned in the README caused symbol lookup errors in certain commands like vim. So, not doing that. In case Gollum does not run, will do:
`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$MCR_ROOT/v92/runtime/glnxa64:$MCR_ROOT/v92/bin/glnxa64:$MCR_ROOT/v92/sys/os/glnxa64:$MCR_ROOT/v92/sys/opengl/lib/glnxa64`
9.	Done

# Steps to install Anaconda and pymatgen
1.	Download Anaconda installer for Linux from: https://www.anaconda.com/download/#linux (it will be a .sh file)
2.	Run it using $ sh Anaconda-000.sh
3.	Answer whatever it asks
4.	Do `$source ~/.bashrc` to set the conda paths etc
5.	Conda is ready! It installs python3.6 in my case. So, whenever I type python, it shows this version. Cool!
6.	Make sure you are connected to the internet. Then install pymatgen using `$ conda install --channel matsci pymatgen`. Will take some time


# Steps to install Pymatgen (Python Materials Genomics) using python3.5
1.	The default python version in ubuntu is 2.7.x which is not adequate for pymatgen and other complex modules
2.	It is also not advisable at all to change this default python installation. So, we need to create a virtual environment for the python v3.5 and then install whatever we want in that virtual environment
3.	`$ sudo pip install virtualenv`
4.	`$ ls /usr/bin/python*`
5.	`$ mkdir ~/build/python3.5_virtualenv`
6.	Do `$ virtualenv -p /usr/bin/python3.5 python3.5_virtualenv` to shift the python3.5 to your man-made virtual environment
7.	Then we need to activate this virtual env by doing `$ source ~/build/python3.5_virtualenv/bin/activate`. This will change the command prompt to “(python3.5_virtualenv) shreeja@shreeja-Precision-Tower-7910:~/build$” 
8.	We can then install any module using pip install ...
9.	To deactivate the virtual environment, do `$ deactivate`.
10.	Refer to this link for more: http://docs.python-guide.org/en/latest/dev/virtualenvs/ 

OR (if you have installed Anaconda in your system)
1.	Use conda: `$ conda create --shreeja my_pymatgen python`. It will install all dependencies for pymatgen.
2.	Then activate this new environment `$conda activate my_pymatgen`
3.	To use pymatgen, work in this environment.


