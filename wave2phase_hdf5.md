# wave2phase_hdf5 
command line utility to generate a [phase_hdf5](https://github.com/flechsig/phase/wiki/phase_hdf5) type file out of [wave_file](https://github.com/flechsig/phase/wiki/wave_file)s, i.e. 4 files (eyre, eyim, ezre, ezim). The program also works for multiple time slices.

### usage
>
**********************************************************************************************  
`usage: wave2phase_hdf5 wavelength list_of_slices outputfile`  
`separator is a <space>`  
`one slice itself is the following list: time_as_double eyrealfilename eyimagfilename ezrealfilename ezimagfilename`
`example: wave2phase_hdf5 1e-10 0.5  eyreal1 eyimag1 ezreal1 ezimag1 1.0  eyreal2 eyimag2 ezreal2 ezimag2 output.hdf5
if the command line is to long use xargs`
*************************************************************************************************