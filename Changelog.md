# NEXTSim Changelog

[Cory R. Thornsberry](https://github.com/cthornsb)

Last updated: July 19, 2019

This changelog is used to keep track of major changes to the NEXTSim master branch
which will directly affect end users. It should be updated any time a branch is
merged into the master branch. 

The most recent release will appear at the top with each release having a header
indicating its commit number (or version number in the future) and date.

## July 19, 2019

[e7801b5->435a913](https://github.com/cthornsb/NEXTSim/compare/e7801b5...435a913)

### Added

* Added true (4pi) isotropic sources
* Added cylindrical detector type
* Added circular PMTs, grease layers, and diffusers as well as conical light-guides
* Added example macro to load external GDML models along with an accompanying example STL file

### Removed

* Removed obsolete ROOT macros 

### Bug Fixes

* Fixed dynamic detector assembly volume size for user-added components such as
  diffusers and light-guides

## July 3, 2019

[ead45d5->e7801b5](https://github.com/cthornsb/NEXTSim/compare/ead45d5...e7801b5)

### Modifications

* Updated example macros to work with modified macro commands
* Moved material definitions from nDetConstruction class to new class nDetMaterials
  in order to decrease the complexity of the detector construction class

### Bug Fixes

* Fixed compiler warning about unused parameter in nDetTrackingAction
* Fixed built-in 252Cf neutron source not emitting neutrons

## July 1, 2019

[Initial Release (ead45d5)](https://github.com/cthornsb/NEXTSim/commit/ead45d5ee1ba997eeec23919be3f5ed9d3535366)
