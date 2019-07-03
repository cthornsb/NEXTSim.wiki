# NEXTSim Changelog

[Cory R. Thornsberry](https://github.com/cthornsb)

Last updated: July 3, 2019

This changelog is used to keep track of major changes to the NEXTSim master branch
which will directly affect end users. It should be updated any time the dev branch 
is merged into the master branch. 

The most recent release will appear at the top with each release having a header
indicating its commit number (or version number in the future) and date.

## July 3, 2019 (e7801b5)

[Commit e7801b5](https://github.com/cthornsb/NEXTSim/commit/e7801b527f23bc417b59eb8e4f67758684e07506)

### Modifications

* Updated example macros to work with modified macro commands
* Moved material definitions from nDetConstruction class to new class nDetMaterials
  in order to decrease the complexity of the detector construction class

### Bug Fixes

* Fixed compiler warning about unused parameter in nDetTrackingAction
* Fixed built-in 252Cf neutron source not emitting neutrons

## July 1, 2019 (ead45d5)

[Commit ead45d5](https://github.com/cthornsb/NEXTSim/commit/ead45d5ee1ba997eeec23919be3f5ed9d3535366)

Initial release
