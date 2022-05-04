**:collision: UNDER CONSTRUCTION...**

_edit me to document down the design of the project frameworks_

# Program Description




## Helper Classes

MDSimulation

- main.cpp creates an object of the class MDSimulation
- class relies on helper classes


MDParameters

- contains parameters loaded from the input file

MDRunOutput

- takes care of all output-related operations

MDRun

- executes the MD loop according to the leap-frog scheme

InteractionCalculator

- performs all interaction-related operations
    - calculation of the forces, virial etc.

```cpp
AveragedRadialDistribution.h
BinaryIO.h
CenterOfMassCalculator.h
CoordinatesAndVelocitiesInitializer.h
InstantaneousRadialDistribution.h

InteractionCalculator.h
MDParameters.h
MDRun.h
MDRunOutput.h

MDSimulation.h

ParameterIO.h
ParameterValidityChecker.h

PeriodicBoundaryConditions.h
RadialDistribution.h
RandomNumberGenerator.h
Timer.h
TrajectoryFileWriter.h
```


## Input
The values for the input parameters are assumed to be consistent with the units specified in the "Theory" section below.


**Usage 1:**  `<executable> <parameter file>`

**Usage 2:**  `<executable> <parameter file> <initial coordsfile>`

where we mostly have naming convention for the additional input files:

---

i). `params.inp`

- always necessary, contains parameters controlling the MD simulation


Example:

```
# Title
Sample input file
#                 NumberAtoms                 AtomicMass                     MDType
                         1000                          1                          0
#                  BoxSize(x)                 BoxSize(y)                 BoxSize(z)
                       10.436                     10.436                     10.436
#               NumberMDSteps                InitialTime                   TimeStep
                         1000                          5                      0.005
#          InitialTemperature          TargetTemperature    TemperatureCouplingTime
                            0                     120.27                        0.1
#                  RandomSeed
                     10021988
#            XVInitialization  CoordInitializationSpread              FinalXVOutput
                            3                          0                          1
#          NAtomsOnBoxEdge(x)         NAtomsOnBoxEdge(y)         NAtomsOnBoxEdge(z)
                           10                         10                         10
#                   EpsilonLJ                    SigmaLJ    InteractionCutoffRadius
                            1                          1                        2.5
#    PropertyPrintingInterval    NumberRadialDistrPoints    RadialDistrCutoffRadius
                           10                        100                        2.5
#            TrajectoryOutput     TrajectoryOutputFormat   TrajectoryOutputInterval
                            0                          2                          5

```

---
ii). `coords.inp`

- optional
- contains initial coords of the atoms


Example:
```
 2 Lennard-Jones atoms at rij=2^1/6 nm, coords x
    2
       0.0     0.0     0.0   
     1.122462  0.0     0.0  
```

# Theory Basis 

## Units
In our program we utilize the dimensionless quantities (reduced units) and apply the appropiate scaling afterwards

<img src="https://user-images.githubusercontent.com/82619264/164908480-830193cc-6537-452f-9c30-2ed50d550b81.png" height="279" width="566">

<img src="https://user-images.githubusercontent.com/82619264/164908667-f97cb12e-3a73-4b29-a859-4f0c0ac422d5.png" height="254.4" width="675.2">

<img src="https://user-images.githubusercontent.com/82619264/164908757-c0b602a6-51da-49ea-92e8-c9f366bb6955.png" height="155.2" width="702.4">


## TABLE:  Input Parameters
| Parameter | Content |
| --- | --- |
| **NumberAtoms** | **number of atoms N** |
| **AtomicMass** | **AtomicMass atomic mass m_i (> 0)** |
| **MDType** | **controls type of MD (constant Etot or constant T)**  |
| | 0 :arrow_right: classical MD, no coupling to temperature bath |
| | 1 :arrow_right: MD with temperature coupling to bath with T = TargetTemperature |
| **BoxSize(x/y/z)** | **lengths of the edges of the periodic box (> 0), a, b and c** |
| **NumberMDSteps** | **number of MD time steps ∆t to be performed** |
| **InitialTime** | **initial time t0 at which the MD simulation is started** |
| **TimeStep** | **MD time step ∆t** |
| **InitialTemperature** | **if > 10−6, defines initial velocities from from a Maxwellian distrubution** |
| **TargetTemperature** | **reference temperature T0 of heat bath (MDType = 1)** |
| **TemperatureCouplingTime** | **coupling time constant τT for coupling to a heat bath (> 0, MDType = 1); the factor c^df_v(kB/2)^{−1} is taken equal to 1.** |
| **RandomSeed** | **random number generator seed to allow for reproducibility** |
| **XVInitialization** | **controls the reading of coordinates X and velocities V from the input file** |
| | 0 :arrow_right: X generated on a lattice, V = 0 |
| | 1 :arrow_right: X from ASCII file, V = 0 |
| | 2 :arrow_right: X from binary file, V = 0 |
| | 3 :arrow_right: X and V from ASCII file |
| | 4 :arrow_right: X and V from binary file |
| **CoordInitializationSpread** | **spread of atoms placed by class CoordinatesAndVelocitiesInitializer around lattice points (XVInitialization = 0)** |
| **FinalXVOutput** | **control writing final X and V to coords.final** |
| | 0 :arrow_right: X and V written to binary file |
| | 1 :arrow_right: X and V written to ASCII file |
| **NAtomsOnBoxEdge(x/y/z)** | **number of atoms to be placed along each box-edge by class CoordinatesAndVelocitiesInitializer (> 0, XVInitialization = 0)** |
| **EpsilonLJ**  | **Lennard-Jones interaction parameter ε** |
| **SigmaLJ** | **Lennard-Jones interaction parameter σ** |
| **InteractionCutoffRadius** | **cut-off radius Rc for evaluating the interaction (< smallest of BoxSize(x/y/z)/2)** |
| **PropertyPrintingInterval** | **controls printing per MD step, every PropertyPrintingInterval (> 0) steps energies, etc. are printed** |
| | ![image](https://user-images.githubusercontent.com/82619264/164916593-733ea163-5f2c-4883-a7e6-9a08b629273c.png)|
| **NumberRadialDistrPoints** | **number of points r for which the radial distribution function g(r) is computed (> 0, RadialDistCutoffRadius > 0)** |
| **RadialDistrCutoffRadius** | **cut-off radius for computing g(r), (< smallest of BoxSize(x/y/z)/2)** |
| **TrajectoryOutput** | **determines whether a trajectory file is created** |
| | 0 :arrow_right: no trajectory file is created |
| | 1 :arrow_right: the coordinates are written every TrajectoryOutputInterval steps to a trajectory file |
| **TrajectoryOutputFormat** | **controls format of writing of trajectory to file** |
| | 0 :arrow_right: time frames are written in binary form |
| | 2 :arrow_right: time frames are written in ASCII form |
| **TrajectoryOutputInterval** | **controls writing of trajectory to coords.traj, every TrajectoryOutputInterval (> 0) steps a time frame is written to file** |


## Appendix - Atom-atom interaction parameters
![image](https://user-images.githubusercontent.com/82619264/166637291-0a418779-6dde-449d-91f9-7bc59b1ae25e.png)



## Appendix - Phase diagram of Lennard-Jonesium
![image](https://user-images.githubusercontent.com/82619264/166637729-590b26a5-593e-4cdd-a445-e0c844b179c2.png)




## Optional task
- Restruction of the code
