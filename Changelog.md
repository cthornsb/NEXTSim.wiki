# NEXTSim Changelog

[Cory R. Thornsberry](https://github.com/cthornsb)

Last updated: August 9, 2019

This changelog is used to keep track of major changes to the NEXTSim master branch
which will directly affect end users. It should be updated any time a branch is
merged into the master branch. 

The most recent release will appear at the top with each release having a header
indicating its commit number (or version number in the future) and date.

| Version                       | Date                   | Source Code |
|-------------------------------|------------------------|-------------|
| [1.08.09.19](#commit_da7f293) | Aug 09, 2019 (current) | [da7f293](https://github.com/cthornsb/NEXTSim/tree/da7f293c6b7142c6356061f002de6632a61df5e5)
| [1.07.19.19](#commit_435a913) | Jul 19, 2019           | [435a913](https://github.com/cthornsb/NEXTSim/tree/435a9134dda6f4c24acdfe8ce9c6bf82b1dea516)
| [1.07.03.19](#commit_e7801b5) | Jul 03, 2019           | [e7801b5](https://github.com/cthornsb/NEXTSim/tree/e7801b527f23bc417b59eb8e4f67758684e07506)
| [1.07.01.19](#commit_ead45d5) | Jul 01, 2019           | [ead45d5](https://github.com/cthornsb/NEXTSim/tree/ead45d5ee1ba997eeec23919be3f5ed9d3535366)

## <a name="commit_da7f293"></a>August 9, 2019

[435a913->da7f293](https://github.com/cthornsb/NEXTSim/compare/435a913...da7f293)

### Added

* Gaussian type single-photon-response<br/>
  `/nDet/output/trace/setFunction 2`
* Particle source with gaussian energy distribution<br/>
  `/nDet/source/setGaussianEnergy <E> <dE>`
* Command for printing status message to stdout<br/>
  `/nDet/output/message <text>`
* Commands to set segmented detector segment width/height<br/>
  `/nDet/detector/setSegmentWidth[Height] <size>`
* Command which prints parameters for all defined detectors<br/>
  `/nDet/detector/printAll`
* Command to set trapezoid angle for elliptical detectors<br/>
  `/nDet/detector/setTrapezoidAngle <angle>`
* Doxygen documentation for user action headers

### Bug Fixes

* Removed all ROOT classes from spectralResponse class in order to fix segmentation
  faults related to TGraph and TF1 objects

## <a name="commit_435a913"></a>July 19, 2019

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

## <a name="commit_e7801b5"></a>July 3, 2019

[ead45d5->e7801b5](https://github.com/cthornsb/NEXTSim/compare/ead45d5...e7801b5)

### Modifications

* Updated example macros to work with modified macro commands
* Moved material definitions from nDetConstruction class to new class nDetMaterials
  in order to decrease the complexity of the detector construction class

### Bug Fixes

* Fixed compiler warning about unused parameter in nDetTrackingAction
* Fixed built-in 252Cf neutron source not emitting neutrons

## <a name="commit_ead45d5"></a>July 1, 2019

[Initial Release (ead45d5)](https://github.com/cthornsb/NEXTSim/commit/ead45d5ee1ba997eeec23919be3f5ed9d3535366)
