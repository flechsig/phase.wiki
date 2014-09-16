# fkoempi
similar to [fkoe](https://github.com/flechsig/phase/wiki/fkoe-FresnelKirchhoff) but does only the integration, no source generation nor pathlength evaluation. It runs on mpi clusters i.e. due to parallel processing it can be much faster. The tool is not yet fully debugged. Output files in [wave_file](https://github.com/flechsig/phase/wiki/wave_file) format and [phase_hdf5](https://github.com/flechsig/phase/wiki/phase_hdf5) format are provided.

## Remarks
Accepts the same input files as [fkoe](https://github.com/flechsig/phase/wiki/fkoe-FresnelKirchhoff). The program uses hardcoded input files (filenames) which must be present in the current directory i.e. `qsub` must be executed in that directory. Option 3 not yet implemented- i.e. one has to use option 1 and 2 in sequence.