## **To install Wannier**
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

  
## **To install VTST**  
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
