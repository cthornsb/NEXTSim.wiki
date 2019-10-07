# Adding New Detector Types to NEXTSim

[Cory R. Thornsberry](https://github.com/cthornsb)

Last updated: October 6, 2019

There are several generic detector geometries built-in to NEXTSim. But of course, you may
eventually want to expand upon existing geometries or add your own custom detector types.
Doing so is relatively easy. This example will walk you through adding your own custom
detector type from scratch.

## Creating a Skeleton Detector Class

All detector types in NEXTSim inherit from the *nDetDetector* class. This base class gives
you access to all detector parameters which are set by the user via macro commands. Let's
start by defining a new detector class called *myDetector*.

For simplicity, we will add the new detector type directly to the bottom of the header
file *nDetDetectorTypes.hh*.

```cpp
class myDetector : public nDetDetector {
public:
	myDetector() : nDetDetector() { }

	myDetector(nDetConstruction *detector, nDetMaterials *matptr) : nDetDetector(detector, matptr) { }

	~myDetector(){ }

	virtual void prepareToBuild();

	virtual void buildDetector();

protected:
};
```

Detector builder classes must override the virtual methods `prepareToBuild()` and
`buildDetector()` of the base class, otherwise nothing will happen when you add the
geometry to the simulation setup area.

To the source file, *nDetDetectorTypes.cc*, we add the following method stubs.

```cpp
///////////////////////////////////////////////////////////////////////////////
// class myDetector
///////////////////////////////////////////////////////////////////////////////

myDetector::~myDetector(){
}

void myDetector::prepareToBuild(){
	// This is where we set the maximum size constraints of the body of the detector
	// so that the detector handler knows how large to make its bounding volume
}

void myDetector::buildDetector(){
	// This is where we actually build the detector geometry and add it to the
	// detector assembly which NEXTSim will automatically generate for us
}
```

The nDetDetectorTypes namespace includes two functions named `getDetectorType`
which NEXTSim uses to build detector geometry whenever the `addGeometry` macro
command is called by the user. To add our custom geometry, we must add entries
to these functions. In the file *nDetDetectorTypes.cc*, we add the statement

```cpp
else if(geom == "mydetector") // My custom detector type
	retval = new myDetector();
```

To the first `getDetectorType` function

```cpp
getDetectorType(const G4String &geom)
```

and, similarly, we add

```cpp
else if(geom == "mydetector") // My custom detector type
	retval = new myDetector(construction, matptr);
```

to the second function

```cpp
getDetectorType(const G4String &geom, nDetConstruction *detector, nDetMaterials *matptr);
```

We now have a skeleton class for adding new custom geometry to NEXTSim. We may test
the new functionality by compiling the source code and running it. You will notice,
however, that if you use the command `/nDet/detector/addGeometry mydetector` followed
by `/nDet/detector/update`, the "detector" will consist of two PMTs at the center of
an empty assembly volume.

![New detector with empty assembly](images/newDetectorType1.png "New detector with empty assembly")

The reason for this is because we didn't add anything to the `buildDetector()` method
in our myDetector class. So let's add something to it.

```cpp
// For fun, let's make a pie-shaped detector with 8 slices and a diameter and height of 10 cm
// Use the G4Tubs constructor to build each pie slice
G4Tubs *pieSlices[8];
for(int i = 0; i < 8; i++)
	pieSlices[i] = new G4Tubs("slice", 0, 5*cm, 5*cm, i*45*deg, 45*deg);

// Now build logical volumes for each slice
G4LogicalVolume *pieSlices_logV[8];
for(int i = 0; i < 8; i++){
	// We use the user scintillator material "scintMaterial" which is set using the command
	//  /nDet/detector/setMaterial <name>
	pieSlices_logV[i] = new G4LogicalVolume(pieSlices[i], scintMaterial, "plateBody_logV");
	
	// Set the visual attributes using the built-in scintillator attributes
	pieSlices_logV[i]->SetVisAttributes(scintVisAtt); 
}

// Place the scintillator slices inside the assembly
G4PVPlacement *pieSlices_physV[8];
for(int i = 0; i < 8; i++){
	// We use the built-in method addToDetectorBody() to add each segment to our assembly
	// for us. Sometimes you would want to use a translation or rotation of the segment
	// within the assembly. But for now, we do not need to do this because our segments
	// already have the correct position and orientation.
	pieSlices_physV[i] = addToDetectorBody(pieSlices_logV[i], "Scint");
```

**NOTE:** The G4Tubs constructor expects the radius and half-length of the cylindrical body,
hence why we use 5cm instead of 10.

Now when we add the "mydetector" geometry to the scene, we see the following

![New detector outside assembly](images/newDetectorType2.png "New detector outside assembly")

We can immediately identify an issue with our new detector. The pie segments themselves
all appear to be working as expected, but it appears that the detector assembly volume (the
white rectangle) has an incorrect size. If we attempt to run a simulation like this, Geant
will throw an error because the detector is not contained within the assembly volume.

We can fix this by adding the size of the detector to our `prepareToBuild()` method. This 
method is called by the detector builder when it is about to generate the assembly volume. 
In order to tell the assembly builder how big our detector will be, we add the following 
to `prepareToBuild()`.

```cpp
// Set the maximum detector body size. Note here that X=Y=Z=10cm in this case
maxBodySize = G4ThreeVector(10*cm, 10*cm, 10*cm);
```

![New detector with incorrect PMT placement](images/newDetectorType3.png "New detector with incorrect PMT placement")

Okay, now the assembly volume is the correct size, but the PMTs are not the correct size
and are not at the correct position. To correct this, we add the following lines to the
end of the `buildDetector()` method.

```cpp
// Update the Z offset and layer width/height
layerSizeX = 10*cm;
layerSizeY = 10*cm;
offsetZ = 5*cm;
```

**NOTE:** NEXTSim allows the user to add "layers" to detector assemblies. These layers
are added between the detector geometry (generated by `buildDetector()`) and include
diffusers, grease, light-guides, and so forth. Since NEXTSim has no way of knowing the
size of the detector we are building, it needs us to explicitly tell it how large the
PMT surfaces of the detector are (because the ends of the detector may not necessarily
be the same size as the maximum extents we set earlier). The variables *layerSizeX* and
*layerSizeY* set the "width" and "height" of the PMT surfaces respectively. The variable
*offsetZ* sets the position of the PMT surfaces along the length of the detector and, thus,
is set to half the length of the detector.

While we're at it, we should fix the shape of the PMTs. To do this, we add 

```cpp
SetSquarePMTs(false); // Disable square PMTs
```

to either the `prepareToBuild()` or `buildDetector()` methods. For simplicity, I'll add it 
below the lines we just added to `buildDetector()`.

![New detector with incorrect PMT size](images/newDetectorType4.png "New detector with incorrect PMT size")

Now the final obvious issue is the size of the PMTs. We can fix this by manually setting
the width and height of the PMTs by adding

```cpp
// Manually set the width and height of the PMTs
pmtWidth = 10*cm;
pmtHeight = 10*cm;
```

When you compile and run, you should see that the PMTs are now the correct size. 

**NOTE:** You may have noticed that we are completely ignoring the detector size variables (*fDetectorWidth*,
*fDetectorHeight*, and *fDetectorLength*) which are set by the user through macro commands. In a
real detector geometry implementation, you would want to change our hard-coded size values to
these variables for added flexibility. For simplicity, we will leave the hard-coded values in
this example.

Everything seems to be working now. Let's fire some neutrons at our new detector and see what
happens. For simplicity, we generate a new macro file

```
# mydetector.mac

# Set the detector rotation
/nDet/detector/setRotation 0 90 0

# Add our new detector type
/nDet/detector/addGeometry mydetector
/nDet/detector/update

# Change the source to a circular beam to illuminate the full face of the detector
/nDet/source/spot 100
/nDet/source/shape circle

# Enable debug output
/nDet/output/debug true

# Generate some events
/run/beamOn 1000
```

and run it using `nextSim -i mydetector.mac`.

Let's look at the photon collection performance of our detector

```
root -l mydetector-001.root
data->Draw("photonComY:photonComX")
```

![New detector optical performance](images/newDetectorResults1.png "New detector optical performance")

**NOTE:** You may have noticed that we are firing neutrons into one of the PMTs. This isn't an
issue in this case. Most neutrons will ignore the insignificant thickness of the PMT and will
scatter inside the detector volume. Keep in mind, however, that you would probably want to
remove the front facing PMT in a real simulation.

Interestingly, even though the detector is segmented, the photon collection at the PMT surface
is distributed as you would expect for a non-segmented cylindrical detector. This is because
we have not defined any optical surfaces between any of the segments. So, due to the way
Geant handles physical interfaces, the optical photons do not "see" the boundaries between
the segments.

To fix this, we'll manually add optical surfaces between the segments. To the `buildDetector()`
method we add the following

```cpp
// Define optical interfaces between the pie segments
// We need to define interfaces between each segment and every other segment
// I know there are probably more elegant ways to do this, but I think this 
// way might be the most clear
std::vector<std::pair<int, int> > neighbors = {std::pair<int, int>(7, 1),
                                               std::pair<int, int>(0, 2),
                                               std::pair<int, int>(1, 3),
                                               std::pair<int, int>(2, 4),
                                               std::pair<int, int>(3, 5),
                                               std::pair<int, int>(4, 6),
                                               std::pair<int, int>(5, 7),
                                               std::pair<int, int>(6, 0)};
// Iterate through the list of every segment's neighbors and define its optical borders
// Note that we are using the user-modifiable optical surface "wrappingOpSurf" which may be set
// using the macro command /nDet/detector/setWrapping <name>
for(int i = 0; i < 8; i++){
	// This slice's first neighbor
	new G4LogicalBorderSurface("Wrapping", pieSlices_physV[i], 
	                           pieSlices_physV[neighbors[i].first], wrappingOpSurf);
	// This slice's second neighbor
	new G4LogicalBorderSurface("Wrapping", pieSlices_physV[i], 
	                           pieSlices_physV[neighbors[i].second], wrappingOpSurf);
}
```

**NOTE:** Here we are using optical surfaces with no physical thickness. Since, in this
case, we are only concerned with the optical performance of our detector, we ignore the
effect any internal reflective material would have on neutron scattering. In more realistic
simulations, you would want to add a physical volume between each segment which corresponds
to the thickness of the actual internal reflective material.

If we run the simulation with the new changes, we see more interesting results.

![New detector optical focusing performance](images/newDetectorResults2.png "New detector optical focusing performance")

Now we see a focusing effect on the photons which is a result of the internal reflective
surfaces which we defined. This also has the added benefit of also increasing our photon
detection efficiency of our PMTs. 

Hopefully you can start to see how powerful Geant is as a simulation tool for detector
development. In this short example, we have constructed a working segmented neutron
detector from scratch. You can continue to build on this example if you wish. One important
optical property we have completely ignored is the interface between each segment and the
outside world. As an independent exercise, you may want to try adding a new cylindrical
bounding volume which contains each of the segments. Then you would be able to define
optical surfaces between each segment and this new bounding volume.
