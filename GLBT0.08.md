# GLBT0.08 1/12º global HYCOM benchmark configuration

This is a 41-layer 1/12 degree fully global HYCOM benchmark.  It is a
HYCOM-only version of the GOFS 3.1 HYCOM_CICE4 setup with the typical
I/O.

The benchmark times are for 1 model day on 1525 processors.  The benchmark
requires about 0.21 GB of memory per processor and about 420 GB of globally
accessible scratch disk.

## To get the input data:

a) Go to _expt_73.7/DATA_. \
b) Edit the location where the input data should go (_DS_) in _get_DATA.csh_. \
c) Execute _get_DATA.csh_ to download and untar the 4 files 
   (1-25GB,2-26GB,3-17GB, 4-800K). 



## To compile HYCOM from the src_2.3.01_relo_mpi directory:

a) Edit _Make_global.csh_ for your machine, compiler, and mpi library.
   This will include sourcing _./config/$(ARCH)\_$(TYPE)_, where TYPE will
   be mpi (or ompi for loop-level OpenMP and MPI, compile in
   _src_2.3.01_relo_ompi_). \
b) If an appropriate _./config/$(ARCH)\_$(TYPE)_ exists, then edit
   _Make.csh_ to source it and create the executable via the command:
   _./Make.csh >& Make.log_.  Existing _./config/$(ARCH)\_$(TYPE)_ files
   can be modified to improve performance or accuracy. \
c) If an appropriate _./config/$(ARCH)\_$(TYPE)_ does not exist, then create
   one using the existing files as a guide and then proceed as in (b). \
d) HYCOM must always be compiled with default REAL at least 64-bits,
   this is typically done with compiler options. 

## To run the benchmark from the expt_73.7 directory:

a) Create a machine specific subdirctory based on the result of the
   uname command, e.g. AIX or IRIX64. \
b) Copy _../EXAMPLE/HY01525.csh_ to this directory.  Edit it to identify
   the scratch and DATA directories (environment variables P,S,D), the
   source code directory (environment variables V) and add any needed
   batch header. \
c) Several machine types are already handled by the standard script.
   If your machine is not included, add a new subsection to each switch
   command for your machine. \
d) Submit the script to your batch system.
e) The benchmark time is the wall time in minutes between the two date
   commands invoked by the script.  The command _../time.csh_ will calculate
   this wall time, assuming that the result of the run is in \*.log.
   There are several other _../*.csh_ scripts which calculate other times
   of interest. \
f) The accuracy critera are that all the numbers on the two output lines
   that include "31174560 mean" agree with _../EXAMPLE/HY01525.acc_ to an
   accuracy of plus or minus 0.01. 

This benchmark can be run on any number of processors for which a
_patch.input_?????s8_ file is provided in _expt_73.7/DATA_.  HYCOM allocates
space for all primary arrays at run time, so a single _src_2.3.01_relo_mpi_
source directory works for all the provided number of processors, i.e. for
379, 511, 759, 875, 1000, 1020, 1525, 1549, 2036, 3032, 3058, 4074, 6060,
8153, 10205, 12189, 12286, 14010, 16282, 24464, and 32641.  The very first
MPI task may require more memory and does some overhead work, and so it
is often advantageous to place it on a lightly loaded node.  This is
typically handled by the batch or "mpirun" subsystem.  Lustre I/O
performance depends on the specifics of your system's configuration, the
number of stripes per file, and on the domain decoposition.  In
particular, do not set the number of stripes larger than mpe in
patch.input.  The stripe-count is set by _lfs setstripe -c_ in the run
script. 
