# add_phaseu_2h5
Command line utility to add an array with the unwrapped phase `/phaseu` to the hdf5. The program exits in case the group `/phaseu` exists. We use the unwrapping algorithm of Herra´ez et al. Applied Optics, Vol. 41, No. 35, pp. 7437, 2002. So far only phase hdf5 files are supported with slice 0 and Ez.

Example: 

    add_phaseu_2h5 tmp.h5