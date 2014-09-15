# fkoempi
similar to [fkoe](https://github.com/flechsig/phase/wiki/fkoe-FresnelKirchhoff) but does only the integration, no source generation nor pathlength evaluation. It runs on mpi clusters i.e. can be much faster. The tool is not yet fully debugged.

## Remarks
Accepts the same input files as [fkoe](https://github.com/flechsig/phase/wiki/fkoe-FresnelKirchhoff). The program uses hardcoded input files (filenames) which must be present in the current directory i.e. `qsub` must be executed in that directory.