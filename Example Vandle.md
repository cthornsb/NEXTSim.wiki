# NEXTSim Output Format

[Cory R. Thornsberry](cthornsb@vols.utk.edu)

Last updated: June 10, 2019

This tutorial uses the example macro in `NEXTSim/mac/vandle.mac`. Alternatively, this macro may be found 
at the following link [vandle.mac](https://raw.githubusercontent.com/cthornsb/NEXTSim/AnlManager/mac/vandle.mac)
This macro may be used to simulate the response of a 3x3x60 cm^3 bar of EJ-200 
scintillator plastic to a point beam of *1 MeV* neutrons.

## Running an Example Macro

First start an interactive NEXTSim session by typing

```bash
nextSim -i vandle.mac -g
```

You should see something similar to the following

![nextCmdSearch output](images/barExampleStart.png "nextCmdSearch output")

Click the green play button \(Run Beam On\) until you see a neutron scatter event
similar to what is shown below

![nextCmdSearch output](images/barExampleEvent.png "nextCmdSearch output")

Once you're sure everything is working properly, open the macro file in a text
editor and uncomment the `beamOn` command by removing the *#*.

```
#/run/beamOn 10000
```

Every 10 seconds, NEXTSim will update you on the event rate as shown below.

![nextCmdSearch output](images/runOutput.png "nextCmdSearch output")

The *RATE* field shows the primary particle event rate while the photon
production and detection rates are shown in parentheses. The ratio of the
photon detection rate to the total photon production rate will give the
approximate light collection efficiency of the detector setup.

We see that (for the example above) the light collection is approximately
20%. This may seem low, but is fairly typical for mylar optical wrapping.
There are several ways to increase detector light collection. One of the
easiest ways to increase light collection is to change the reflective
wrapping using `/nDet/detector/setWrapping`, but that will not be covered
in this example.

## Interacting with the Output

Running the vandle.mac macro will output a file named **vandle-xxx.root** where
*xxx* is the run number. Every output tree will have a branch of type
*nDetEventStructure* which contains basic information about each event in
the tree. The data structure of this branch is shown in the table below.

| TTree Member | Type         | Description |
|--------------|--------------|-------------|
| threadID     | short        | ID of the thread handling the event (in MT mode)
| runNb        | short        | Geant4 run number (incremented whenever `beamOn` is called)
| nScatters    | short        | Number of times the primary particle scatters in the detector
| nDepEnergy   | double       | Total energy deposited in the detector (in MeV)
| nInitEnergy  | double       | Initial energy of the neutron (in MeV)
| nAbsorbed    | bool         | Flag indicating whether the neutron was captured inside the detector
| goodEvent    | bool         | Flag indicating that at least one optical photon was detected

Since a single detector was defined in the macro, a branch of
type *nDetOutputStructure* will be added to the output tree. The
data structure of this branch is shown in the table below.

| TTree Member | Type         | Description |
|--------------|--------------|-------------|
| nPhotonsTot  | unsigned int | Total number of optical photons produced by primary particle scattering
| nPhotonsDet  | unsinged int | Number of optical photons detected at one of the photo-sensitive surfaces
| lightBalance | double       | Ratio of the difference of left and right TQDC to the sum of left and right TQDC
| photonDetEff | double       | Ratio of optical photons detected by a PMT to the total number of photons generated
| barTOF       | float        | Left/right PMT averaged primary particle time-of-flight (in ns)
| barQDC       | float        | Square root of the product of the left/right TQDC
| barMaxADC    | float        | Square root of the product of the left/right pulse maxima
| photonComX   | double       | Optical photon center-of-mass along the width of the detector (in mm)
| photonComY   | double       | Optical photon center-of-mass along the thickness of the detector (in mm)
| reconComX    | double       | Anger logic reconstructed photon center-of-mass along the width of the detector (in mm)
| reconComY    | double       | Anger logic reconstructed photon center-of-mass along the thickness of the detector (in mm)
| photonComCol | short        | Scintillator column corresponding to the photon center-of-mass (for modular detectors)
| photonComRow | short        | Scintillator row corresponding to the photon center-of-mass (for modular detectors)

For example, if we plot *barTOF* we observe the time response of the detector for 
the *1 MeV* neutron beam,

```
data->Draw("barTOF>>(150,60,90)","goodEvent")
```

![nextCmdSearch output](images/barTOF1.png "nextCmdSearch output")

Note that this plot is gated on *goodEvent==true*, this means that we require
both the left and right PMTs to detect at least one optical photon. When we use
this gate, the number of entries for this example is 5659. Since we simulated
10000 events, this gives an intrinsic detector efficiency of 56.6% at *1 MeV*
which is reasonable for a plastic scintillator of this thickness (and no light
response threshold). 
