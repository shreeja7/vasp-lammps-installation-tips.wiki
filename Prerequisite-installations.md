**Install Intel® Parallel Studio XE Cluster Edition for Linux:**

If you are a student in a university, you can download the latest Intel Parallel Studio for parallel Fortran and C++ compilers, MKL libraries etc. These are known to speed up programs a lot.

1. Register yourself and download the ~4 GB file from https://registrationcenter.intel.com/en/ 
2. Unpack it and enter it and then do $ sh install.sh
3. Follow all directions, give the license number as mentioned in webpage/email you receive after registration and continue.
4. After it’s done, edit ~/.bashrc file or /etc/bash.bashrc (take a backup first) for all users and write this:  `export PATH=$PATH:/opt/intel/compilers_and_libraries_2017/linux/bin/intel64:/opt/intel/impi/2017.0.098/intel64/bin`
5.  Voila! Now you can access all ifort, icc, mpicc, mpiifort, bleh bleh bleh. ^_^


**Install openmpi Intel C++ and Fortran compilers:**

We can continue using the mpi executables that come with the above Intel Parallel Studio, but I faced some issues initially while installing VASP solely with Intel MPI. So I switched over to using OpenMPI based mpi executables "wrapped" around the Intel Fortran and C++ compilers.

1. For this to work, we need to install Intel Parallel Studio XE student edition which is free! It contains Intel compilers for C++ and fortran, icc and ifort. 
2. Download OpenMPI latest version from its website: [OpenMPI](https://www.open-mpi.org/software/ompi/v4.0/) and then do the following:
   1. We will install all OpenMPI based executables in a custom directory so as not to interfere with the built-in mpi executables and libraries in your Ubuntu. So `mkdir openmpi-2.0.0-INTEL_17.0` (or any directory name of your choice)
   1. Untar the downloaded OpenMPI package and do `$./configure CC=icc CXX=icpc F77=ifort FC=ifort prefix=~/build/openmpi-2.0.0-INTEL_17.0`
   2. `sudo bash`
   3. `make install`
   4. _ERROR_TIPS:_ If you get ld: link failed Bad value error, just check if $LD_LIBRARY_PATH points to where the lib files are. For ex - here it should be $LD_LIBRARY_PATH = /opt/intel/compilers_and_libraries_2017.1.132/linux/compiler/lib/intel64/>:${LD_LIBRARY_PATH}
   5. `make all`
2.	Also to change the compilier wrappers for mpicc, mpiifort, etc:
1.	Refer to: http://stackoverflow.com/questions/3353119/how-to-force-openmpi-to-use-gcc-instead-of-icc-is-recompiling-openmpi-necessary and https://www.open-mpi.org/faq/?category=mpi-apps#override-wrappers-after-v1.0 
2.	Do $ more /usr/share/openmpi/mpicc-wrapper-data.txt to find out current compiler. Note the compiler=gcc. 
3.	To change this we need to do something like:  export OMPI_CC=icc

