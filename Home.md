# Welcome to the PHASE wiki!

PHASE is a physical optics software package. 

## NEW Features
* Aug 13, 2015 GNU gfortran compiler can also be used
* Sep 23, 2014 add Gaussian source, as source 1, input waist, nyz, wyz, dist, power normalized to 1 W
* May 7, 2020 VLS grating- suggest vls parameters
* Oct 29, 2020 phasepython - reflec function

## Installation
* [prerequisites](https://github.com/flechsig/phase/wiki/prerequisites)
* [configuration](https://github.com/flechsig/phase/wiki/configuration)
* [build](https://github.com/flechsig/phase/wiki/build)

## Programs/ Tools

* [fkoe](https://github.com/flechsig/phase/wiki/fkoe-FresnelKirchhoff) - numerical solution of Fresnel- Kirchhoff integral
* [fkoempi](https://github.com/flechsig/phase/wiki/fkoempi-FresnelKirchhoff) - numerical solution of Fresnel- Kirchhoff integral using mpi
* [idlphase](https://github.com/flechsig/phase/wiki/idlphase) - idl interface and tool box (obsolete - replaced by phasepython)
* [phaseextract](https://github.com/flechsig/phase/wiki/phaseextract) - calculate individual abberrations
* [phasempi](https://github.com/flechsig/phase/wiki/phasempi) - mpi version of phase
* [phaseopti](https://github.com/flechsig/phase/wiki/phaseopti) - optimize beamlines
* [phasepython](https://github.com/flechsig/phase/wiki/phasepython) - python interface and tool box
* [phaseqt](https://github.com/flechsig/phase/wiki/phaseqt) - full featured program for physical optics, geometrical optics and Fourier optics with qt gui
* [phasesrv](https://github.com/flechsig/phase/wiki/phaseqt) - server version of phase
* [PhaseStation](https://github.com/flechsig/phase/wiki/PhaseStation) - live version, iso file- phase from CD, USB or virtual 

### file types
* [genesis_hdf5](https://github.com/flechsig/phase/wiki/genesis_hdf5)
* [phase_hdf5](https://github.com/flechsig/phase/wiki/phase_hdf5)
* [txtlog](https://github.com/flechsig/phase/wiki/txtlog)
* [wave_file](https://github.com/flechsig/phase/wiki/wave_file)

### utilities
* [add_phaseu_2h5](https://github.com/flechsig/phase/wiki/add_phaseu_2h5)
* [genesis_hdf5_2wave](https://github.com/flechsig/phase/wiki/genesis_hdf5_wave) 
* [genesis2phase_hdf5](https://github.com/flechsig/phase/wiki/genesis2phasehdf5) 
* [phase_hdf5_2wave](https://github.com/flechsig/phase/wiki/phase_hdf5_2wave) 
* [txtlog2phase_hdf5](https://github.com/flechsig/phase/wiki/txtlog2phase_hdf5) 
* [wave2genesis_hdf5](https://github.com/flechsig/phase/wiki/wave2genesis_hdf5) 
* [wave2phase_hdf5](https://github.com/flechsig/phase/wiki/wave2phase_hdf5) 


## Examples

## Documentation
* [Beginners Guide to PHASE](https://github.com/flechsig/phase/tree/master/doc/Manual-9.pdf)
* [phase4idl](https://github.com/flechsig/phase/tree/master/doc/MANUAL-phase4idl.pdf)

## Help

### git - getting started, alternatively read the  [git book](http://git-scm.com/book/)
configure git
* `git config --global user.name "Uwe Flechsig"`
* `git config --global user.email "uwe.flechsig@psi.ch"`
* `git config --global core.editor emacs`
* `git config --global alias.br branch`
* `git config --global alias.co checkout`
* `git config --global alias.ci commit`
* `git config --global alias.st status`
* `git config --global alias.hist log --pretty=format:"%h %ad | %s%d [%an]" --graph --date=short`
* `git config --list`

fetch the repository (_clone_ a repository - like cvs checkout)- git will create in the current directory a subdirectory _phase_ 
* `git clone https://flechsig@github.com/flechsig/phase.git` with account to be able to push
* `git clone https://github.com/flechsig/phase.git` anonymous (no push)
* `git add file.c`
* `git commit -m 'new file'`
* `git status`
* `git diff`
* `git rm filename`
* `git mv file_from file_to`
* `git log`
* `git remote -v` shows the original repository
* `git remote set-url origin https://flechsig@github.com/flechsig/phase.git` sets the personal url if I first checked out with anonymous or want to switch to ssh
* `git fetch`
* `git push`
* `gitk helloworld.c` shows the history of a file

