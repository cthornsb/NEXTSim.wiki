# External GDML Models

[Cory R. Thornsberry](https://github.com/cthornsb)

Last updated: July 19, 2019

NEXTSim has the ability to load 3d geometry from input files using Geometry 
Description Markup Language (GDML). GDML files may be used to import custom
geometry into your detector setup.

## Generating GDML Files

GDML files may be generated in various ways. A common way to do this is to
start with an STL file. AutoCad, for example, does not export directly to 
the GDML format so we'll need another intermediate step to convert an AutoCad
STL output mesh to a GDML file which NEXTSim can read.

Once you have an STL file you want to convert, you may use *stl2gdml* in order
to convert it to GDML. To download and compile stl2gdml,

```bash
git clone https://github.com/cthornsb/stl2gdml
cd stl2gdml
make
```

The compiled executable will be generated at *stl2gdml/exec/stl2gdml.a*. From here,
you may copy the executable to your bin, make a symbolic link, or call the program
in place. For the purpose of this example, I'll assume stl2gdml is included in your
path somewhere.

We need to use *stl2gdml* to convert the STL file. As of the time of the writing of
this example, the command syntax for stl2gdml is

```bash
stl2gdml <output> <input> [input2 input3 ...] [options]
```

The argument *output* is the filename of the output parent GDML file. Due to the way 
Geant reads in external GDML files, it is possible to define very complex models with
many different sub-segments. The parent GDML file may be used to link different sub-segment
files together. For stl2gdml, the sub-segment STL files are defined as *input*, *input2*, 
*input3*, and so on. For however many input STL files the user sepcifies, stl2gdml will
convert all files to GDML and will add all of their filenames to the parent GDML file.

As a simple example, we will convert an example STL file to GDML and import it into
NEXTSim. First, cd to the install directory of NEXTSim and then run stl2gdml on the
example file *stl/LightGuide3in.stl* using

```bash
~/opt/stl2gdml/exec/stl2gdml.a gdml/LightGuide3in.gdml stl/LightGuide3in.stl --unit in --debug
```

Note that the STL standard does not include information on units of length, so
we include the option *--unit in* which tells the program that all vertices defined
in the input STL file are in units of inches.

Debug output for stl2gdml is shown below. Most of the debug output is extraneous, but
it does show the total size of the input model in mm as well as the number of vertices
and polygons loaded from the STL file. This output may be used to ensure that the correct
length unit has been selected.

![Debug output from stl2gdml](images/stl2gdmlOutput.png "Debug output from stl2gdml")

From one input STL file, two GDML files have been generated. The file *stl/LightGuide3in.gdml*
is the converted GDML file corresponding to the physical geometry from LightGuide3in.stl and the 
file *gdml/LightGuide3in.gdml* is the parent GDML file which contains the position, rotation, and
physical volumes of all sub-segments (in our case only one sub-segment is defined). 

## Loading GDML Files Into NEXTSim

The parent GDML file may be moved around, but because of how Geant reads in sequential GDML 
sub-segments, the file paths in the parent GDML file **must** be defined relative to the 
current directory when NEXTSim is run. So we should run stl2gdml in whatever directory we
plan to run NEXTSim in. For now, we'll just run it in the the NEXTSim directory because that's
where we used stl2gdml to convert our STL file.

The simplest way to load a GDML file into NEXTSim is by using the command 
*/nDet/detector/loadGDML* which will place the model at a specified point in 3d space.
The syntax for *loadGDML* is 

```
/nDet/detector/loadGDML <filename> <posX> <posY> <posZ> <rotX> <rotY> <rotZ> <matString>
```

Where descriptions of all parameters are given in the table below

| Parameter | Description |
|-----------|-------------|
| filename  | Filename of the input GDML file
| posX(Y,Z) | X, Y, and Z position of the center of the model (in mm)
| rotX(Y,Z) | Rotation about the X, Y, and Z axes (in degrees)
| matString | The NIST database name of the material to use for the model

First we open an empty interactive session

```bash
nextSim -g
```

and then load the GDML file we generated in the previous section

```
/nDet/detector/loadGDML gdml/LightGuide3in.gdml 0 0 0 0 0 0 G4_SILICON_DIOXIDE
/nDet/detector/update
```

When we input this command, NEXTSim informs us that it has successfully (or unsuccessfully) 
loaded the input GDML file. 

```
nDetConstruction: Loaded GDML model (name=LightGuide3in_p) with size x=76.2 mm, y=76.2 mm, z=12.7 mm
```

The name of the model assembly is simply the name of the STL file plus *_p* indicating 
this is the parent volume. The maximum size of the model is shown to be 76.2 mm or 3 
inches, as expected (since this is a 3 inch light-guide). And finally, we see the 
loaded GDML model in the NEXTSim setup as shown below.

![GDML Light-Guide](images/gdmlLoadedModel.png "GDML light-guide loaded from a file")

### Loading GDML Components

Sometimes, you may want to add a component directly to a detector (referred to as GDML 
light-guides in NEXTSim), instead of adding it to the world as a standalone object. 
The example macro *mac/gdml.mac* includes all the commands you will need in order 
to load the converted STL file into a NEXTSim detector. The contents of the macro 
are shown below.

```
# gdml.mac
# Cory R Thornsberry
# Demonstrates how to load external GDML models and manipulate them as well
# as how to add user-defined detector components such as grease and diffusers

# Construct a generic bar detector 3x3 in^2 and 12" long
/nDet/detector/setDetectorLength 30.48
/nDet/detector/setDetectorWidth 7.62
/nDet/detector/setDetectorThickness 76.2
/nDet/detector/setPmtDimensions 50.8
/nDet/detector/setMylarThickness 0.025
/nDet/detector/setGreaseThickness 1

# Set the detector position to 100 cm and add it to the scene
/nDet/detector/setPosition 100 0 0 cm
/nDet/detector/addGeometry rectangle

# Add a 5 mm thick quartz diffuser layer (with 1 mm of optical grease)
/nDet/detector/addGreaseLayer 76.2 76.2 1
/nDet/detector/addDiffuserLayer 76.2 76.2 5

# Load a test assembly (and some more grease)
/nDet/detector/addGreaseLayer 76.2 76.2 1
/nDet/detector/loadLightGuide gdml/LightGuide3in.gdml 90 0 0 G4_SILICON_DIOXIDE

# Update the scene
/nDet/detector/update
```

The command of interest here is */nDet/detector/loadLightGuide*, which tells NEXTSim
to load a light-guide from a GDML file and place it on both ends of the detector. This
is different than the command */nDet/detector/loadGDML* which we used previously to 
load the model and place it at an arbitrary point in 3d space. Now simply run the 
macro in an interactive session

```bash
nextSim -i mac/gdml.mac -g
```

The constructed detector should look like

![GDML Light-Guide Detector](images/gdmlLightGuide.png "GDML light-guide attached to a rectangular detector")

Note the order of the layers we added using the macro commands. After we add the
rectangular detector, we add a *5 mm* diffuser layer and then we add the light-guide
from the GDML file. The layers are added in the order which we define them in the
macro and a PMT is always affixed to the ends of the detector.

If we now simulate some events, we can see how the layers we added affect the
propagation of optical photons within the detector.

![GDML Light-Guide Detector Event](images/gdmlLightGuideEvent.png "An event in a rectangular detector with a GDML light-guide attached")

