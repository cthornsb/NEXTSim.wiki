# Particle Sources

[Cory R. Thornsberry](https://github.com/cthornsb)

Last updated: June 7, 2019

NEXTSim's primary particle generator is a derived class of G4GeneralParticleSource
(GPS) and adds functionality which makes defining a source in Geant more transparent
than interacting directly with the GPS base class. The Geant GPS has its own messenger
which means that the user may still interact direclty with the base GPS using low level
macro commands. This document will detail only commands available through the NEXTSim
particle generator class.

## Built-In Sources

By default, NEXTSim uses a point-beam source of *1 MeV* neutrons moving along the +X axis.
By using the command 

```
/nDet/source/type <name> [energy(MeV)]
```

the user may specify any of the built in particle beams. The built-in sources are listed in the table below.

| Neutron Sources             | Gamma-Ray Sources           | Electron Sources         |
|-----------------------------|-----------------------------|--------------------------|
| neutron                     | gamma                       | electron                 |
| 252Cf<sup>[1](#252cf)</sup> | laser<sup>[2](#laser)</sup> | 90Sr                     |
|                             | 137Cs, 60Co, 133Ba, 241Am   |                          |

<a name="252cf">1</a>: The Californium-252 source uses the neutron energy spectrum of [Mannhart (pg. 305)](https://inis.iaea.org/search/search.aspx?orig_q=RN:20082947)<br/>
<a name="laser">2</a>: The *energy* argument is expected to be in units of *nm* for the laser type

As an example, if you wanted to define a beam of *2.3 MeV* gamma-rays, you could simply type

```
/nDet/source/type gamma 2.3
```

The energy (or wavelength) here is optional and will default to *1 MeV* (420 nm) whenever
the user does not specify a value. If, instead, you wanted to use a built-in "check"
source you could type

```
/nDet/source/type 60Co
```

This would define a beam of gamma-rays with energies from the de-excitation spectrum of
Cobalt-60. These sources are useful for testing detector response to standard calibration
sources found in the lab. 

### Cobalt-60 Source

The pre-defined 60Co source is a special type of particle source which supports, what is
referred to in NEXTSim, as back-to-back particle emission. This means that the *1.17 MeV*
and *1.33 MeV* gamma-rays from 60Co will be emitted simultaneously from the same point
with directions which are anti-parallel with respect to one another. This is shown below
for a simple setup with two detectors.

![NEXTSim 60Co source test](images/twoDetector.png "NEXTSim 60Co source test")

Note that the world origin and source position are indicated by a red circle and that
both detectors have a valid detection event. A source of this type can be used to test
the time resolution performance between two detectors as shown in the time difference
spectrum below.

![NEXTSim 60Co source test time difference](images/twoDetectorTOF.png "NEXTSim 60Co source test time difference")

## Adding Discrete Energy Levels

Additionally, the user may add their own energy levels to the pre-defined sources or build 
their own from scratch. For example, say we wanted to add a *1234 keV* gamma line with an 
intensity of 45%. To do this we use the command

```
/nDet/source/addLevel 1234 45 gamma
```

Note that the intensity (45) and particle name (gamma) are optional and by default the
`addLevel` command will add the requested energy level as a gamma-ray with an intensity
of 100%. Also note that the units used for intensity are arbitrary since the total intensity 
of the source depends upon the sum of all defined energy levels. For example, if you defined
a mixed source using

```
/nDet/source/addLevel 1234 100 gamma
/nDet/source/addLevel 2468 50 neutron
```

the resultant source would emit *1.234 MeV* gamma-rays 2/3 of the time and *2.468 MeV* neutrons
for the remaining 1/3. In this way, the `addLevel` command allows you to create very complex 
sources from the ground up.

Defining a new source type using `/nDet/source/type` will clear any previously defined particle
sources or energy levels but adding a new energy level using `/nDet/source/addLevel` will simply
append the new level to the spectrum. To clear the source manually, use the command

```
/nDet/source/reset
```

## Beam-profile Shapes

The default beam shape is a point-beam i.e. an infinitely thin line of particles. To simulate
a more realistic beam-profile, NEXTSim offers multiple beam-profile shapes including `point
circle annulus ellipse square rectangle vertical horizontal gauss`. One of these shapes may
be selected by using

```
/nDet/source/shape <shape>
```

There are two radius parameters, the primary radius **R** and the secondary radius **R0** and
may be set using the commands `/nDet/source/spot` and `/nDet/source/spot0` respectively. The table 
below summarizes how the primary and secondary radii are used by NEXTSim to build the profile of each beam shape.

| Shape      | Radius (primary)                                         | Radius0 (secondary)                 |
|------------|----------------------------------------------------------|-------------------------------------|
| point      | N/A                                                      | N/A                                 |
| circle     | Outer radius                                             | N/A                                 |
| annulus    | Outer radius                                             | Inner radius                        |
| ellipse    | X-axis radius (width)                                    | Y-axis radius (height)              |
| square     | Half X and Y axis dimension (half-width and half-height) | N/A                                 |
| rectangle  | Half X-axis dimension (half-width)                       | Half Y-axis dimension (half-height) |
| vertical   | Half Y-axis dimension (half-height)                      | N/A                                 |
| horizontal | Half X-axis dimension (half-width)                       | N/A                                 |
| gauss      | FWHM along the X-axis (width)                            | FWHM along the Y-axis (height)      |

Note that both radii values are not always used and that the values are **always** given in *mm*.
The following commands

```
/nDet/source/shape annulus
/nDet/source/spot 50
/nDet/source/spot0 25
```

define an annular (halo) beam with an inner radius of *25 mm* and an outer radius of *50 mm*. To
check that the source is behaving the way we want, we may use the command

```
/nDet/source/test <filename> <Nevents>
```

to generate a root file named **filename** containing **Nevents** simulated source events. The structure
of the tree in the output file is shown below.

| Name     | Type        | Description                                               |
|----------|-------------|-----------------------------------------------------------|
| energy   | double      | Energy of the generated particle (in MeV)                 |
| theta    | double      | Polar angle with respect to the beam axis (+X by default) |
| pos\[3\] | double\[3\] | Originating position of the particle (in mm)              |
| dir\[3\] | double\[3\] | Direction unit vector of the particle                     |

The initial positions of all N events are shown in the figure below.

![NEXTSim annular source test](images/annularTest.png "NEXTSim annular source test")

Notice that the beam-profile is in the Y-Z plane and is normal to the X-axis (i.e. the default
direction of the beam). Additionally, a less powerful command

```
/nDet/source/sample [Nevents]
```

may be used to simply test the energy output of the source. If **Nevents** is not specified,
a single energy will be output to stdout. If it is specified, a list of energies will be 
output to the screen. This is useful for quickly assessing the energy spectrum of a defined
source.

## Aiming the Beam

The default direction of the beam is along the positive X-axis. The user has the option to change
this, if desired, by using the command

```
/nDet/source/direction <x> <y> <z>
```

where **x**, **y**, and **z** are the rotation about the X, Y, and Z axes respectively and are
given in degrees. So, for example

```
/nDet/source/shape circle
/nDet/source/spot 30
/nDet/source/direction 45 -45 0
```

creates a circular beam rotated by 45 degrees about the X-axis and -45 degrees about the Y-axis.

![NEXTSim circular source test](images/circularTest.png "NEXTSim circular source test")

### Psuedo-Isotropic Sources

NEXTSim allows the use of psuedo-isotropic sources. Here, we use psuedo-isotropic because the
source is not given a truely isotropic 4pi coverage. Instead, NEXTSim will select a uniformly
distributed random point inside of the detector and will aim the particle at that point. This
will allow the entire detector to be illuminated by the source, without wasting time by
generating events which will never intersect the detector. To enable/disable psuedo-isotropic 
mode simply type

```
/nDet/source/iso <true/false>
```

Let's define a simple detector and use the annular beam from above but set it to psuedo-isotropic mode

```
# file: isoTest.mac

# Define a 5x5x30 cm^3 detector 50 cm from the source
/nDet/detector/setDetectorLength 30
/nDet/detector/setDetectorWidth 5
/nDet/detector/setDetectorThickness 50
/nDet/detector/setPosition 50 0 0 cm
/nDet/detector/addGeometry rectangle
/nDet/detector/update

# Define a psuedo-isotropic halo beam source
/nDet/source/shape annulus
/nDet/source/spot 50
/nDet/source/spot0 25
/nDet/source/iso true

# Now test it
/nDet/source/test test.root 10000
```

which produces the following polar angle distribution

![NEXTSim isotropic source test](images/isoTest.png "NEXTSim isotropic source test")

Notice that whereas before the polar angle of all generated beam particles about the beam
axis was zero degrees (i.e. a pencil-beam), now the polar angle extends to almost 20 degrees
with respect to the X-axis. If we check the maximum expected angle, based on the geometry
above, we get a value of `17.5 degrees` which is exactly what we see in the distribution. As
you move the detector, or change its dimensions, you will see the polar angle distribution
change.

## Sources With Energy Distributions

Sources with arbitrary energy distributions may be defined using NEXTSim. The easiest
example of this is the built-in Californium-252 neutron source

```
/nDet/source/type 252Cf
```

which produces a source with the energy distribution shown below.


![NEXTSim 252Cf neutron energy spectrum](images/cf252Spectrum.png "NEXTSim 252Cf neutron energy spectrum")

NEXTSim also has the ability to read in energy distributions from an ascii file. The input
file must contain pairs of data. The first pair defines the lower edge of the first energy bin
(in *MeV*) and a junk value. All following pairs must contain the upper edge of each energy bin
(again, in *MeV*) and an intensity value. The intensity is defined with respect to the total
sum of all intensities. An example of such a distribution is shown below.

```
0.0	0.0
1.0	0.0
2.0	1.0
3.0	1.0
4.0	0.0
```

In order to use this as a NEXTSim source, use the command

```
/nDet/source/edist <filename>
```

Reading in the six pairs listed above results in an energy histogram distribution with four
bins (the low edge is at *0 MeV* and the high edge is at *4 MeV*). Note that, by default, Geant 
will use linear interpolation for user-defined energy distributions. This may be changed by 
using the command `/nDet/source/inter`. Testing the energy distribution of this source gives

![NEXTSim energy distribution test](images/energyDistTest.png "NEXTSim energy distribution test")

### Setting the Energy Range of a Distribution

When an energy distribution is read in from a file, NEXTSim will use the lower and upper bounds
of the histogram defined in the file. If the user requires only a specific range of particle
energies, it is possible to restrict this range by using the command

```
/nDet/source/range <Elow(MeV)> <Ehigh(MeV)> <junk>
```

Note that *junk* is a required argument even though it is not used. This is currently a limitation
of the messenger used for the source. 

NOTE: As of Geant4 10.04, it is **not possible** to set the energy range for arbitrary energy distributions
due to a limitation of the G4SPSEneDistribution class. This includes the built-in 252Cf source as well
as user-defined energy distributions.

