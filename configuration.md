# Configure
Phase uses the GNU autoconfig tools to create the makefiles for the individual installations. Phase relies on various other packages which must be installed in advance, some are essential (fortran compiler) others optional (hdf5 support). 

On a standard linux installation with root access the additional packages can easily be installed on their default paths- the configuration is straight forward. With packages in non-standard paths and without root access the configuration can become challenging.

_./configure --help_ prints the options 