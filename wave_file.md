# wave file type
Wave is a software package written by Michael Scheer. It can be used to calculate the electrical field distribution of undulators and bending magnets. The output files for Phase are 4 files for the electrical fields. The first line gives the dimension nz, ny, the following lines are 3 columns, z, y, f(z,y). 

**Attention**: The units are mm. The Phase routines assume a fixed equidistant grid and that z runs fast (in principle the file format is more generic). [Example file](https://github.com/flechsig/phase)  