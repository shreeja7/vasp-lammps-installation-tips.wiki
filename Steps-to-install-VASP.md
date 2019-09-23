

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

   