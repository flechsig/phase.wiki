# txtlog2phase_hdf5 
command line utility to generate a [phase_hdf5](https://github.com/flechsig/phase/wiki/phase_hdf5) type file out of [txtlog](https://github.com/flechsig/phase/wiki/txtlog) .  The generated hdf5 file has the correct format.  The data array is initialized with 0.0 and filled point by point. ! There is no test whether a point is really filled.

### usage

`usage: txtlog2phase_hdf5 inputfile outputfile`  
