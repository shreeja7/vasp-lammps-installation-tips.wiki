1.	Download Wannier90 from  http://www.wannier.org/download.html
2.	Extract and enter.
3.	cp ./config/make.sys.ifort ./make.sys (replace inc for sys for wannier90-2.1)
4.	Edit ./make.sys to include the following:
1.	F90 = ifort
2.	COMMS=mpi
3.	MPIF90=mpiifort
4.	LIBDIR=/opt/intel/mkl/lib/intel64 <wherever your Intel mkl libraries are>
5.	LIBS   =  -L$(LIBDIR) -lmkl_core -lmkl_intel_lp64 -lmkl_sequential -lpthread
5.	Then do $make wannier lib test w90vdw w90pov. Done!
6.	Go back to Step 9 an install a running version of vasp
7.	Then modify the winning makefile:
◦	Add -DVASP2WANNIER90 to “ CPP = “ options
◦	Add /home/mslab/build/wannier90-2.0.1/libwannier.a as library destination to “LIB  = -L../vasp.5.lib -ldmy  ../vasp.5.lib/linpack_double.o $(LAPACK     $(BLAS)”
8.	Recompile. It works! Wannier90 is installed
9.	To install VTST, download codes from http://theory.cm.utexas.edu/vtsttools/download.html and extract it in build
10.	Change the main.F file in vasp folder:
◦	CALL CHAIN_FORCE(T_INFO%NIONS,DYN%POSION,TOTEN,TIFOR, &
◦	     TSIF,LATT_CUR%A,LATT_CUR%B,IO%IU6)
◦	Argument TSIF is the new addition here
11.	Copy contents of VTST code to Vasp folder. It will replace chain.F file. Accept the replacement
12.	Then in winning makefile type these before chain.o:
◦	bfgs.o dynmat.o  instanton.o  lbfgs.o sd.o   cg.o dimer.o bbm.o \
◦	fire.o lanczos.o neb.o  qm.o opt.o
13.	Then do clean recompiling (compile from start)
14.	Yay! VTST also good.
20.	But remember to do $ ulimit -u unlimited and $ ulimit -s unlimited before running VASP to avoid SISEGV faults. Oh, and also, I found the golden rule ----- “always use <1 core/atom”!
21.	^_^
