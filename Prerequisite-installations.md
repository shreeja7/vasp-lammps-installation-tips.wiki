**Install Intel® Parallel Studio XE Cluster Edition for Linux:**

If you are a student in a university, you can download the latest Intel Parallel Studio for parallel Fortran and C++ compilers, MKL libraries etc. These are known to speed up programs a lot.

1. Register yourself and download the ~4 GB file from https://registrationcenter.intel.com/en/ 
2. Unpack it and enter it and then do $ sh install.sh
3. Follow all directions, give the license number as mentioned in webpage/email you receive after registration and continue.
4. After it’s done, edit ~/.bashrc file or /etc/bash.bashrc (take a backup first) for all users and write this:  export PATH=$PATH:/opt/intel/compilers_and_libraries_2017/linux/bin/intel64:/opt/intel/impi/2017.0.098/intel64/bin
5.  Voila! Now you can access all ifort, icc, mpicc, mpiifort, bleh bleh bleh. ^_^
