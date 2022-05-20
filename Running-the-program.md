## Input file
for the input file we utilize the one from the ex06, provided in the lecture repository

`params.inp`

```
# Title
Sample input file
#                 NumberAtoms                 AtomicMass                     MDType
                         1000                          1                          1
#                  BoxSize(x)                 BoxSize(y)                 BoxSize(z)
                       10.436                     10.436                     10.436
#               NumberMDSteps                InitialTime                   TimeStep
                         1000                          0                      0.005
#          InitialTemperature          TargetTemperature    TemperatureCouplingTime
                       120.27                     120.27                        0.1
#                  RandomSeed
                     10021988
#            XVInitialization  CoordInitializationSpread              FinalXVOutput
                            0                          0                          1
#          NAtomsOnBoxEdge(x)         NAtomsOnBoxEdge(y)         NAtomsOnBoxEdge(z)
                           10                         10                         10
#                   EpsilonLJ                    SigmaLJ    InteractionCutoffRadius
                            1                          1                        2.5
#    PropertyPrintingInterval    NumberRadialDistrPoints    RadialDistrCutoffRadius
                            1                        100                        2.5
#            TrajectoryOutput     TrajectoryOutputFormat   TrajectoryOutputInterval
                            0                          2                          5
```

## Output file
There are already 


`coords.final`
![image](https://user-images.githubusercontent.com/82619264/169520475-302d01d7-6750-4f4a-90bc-67f9981bfbe9.png)


`coords.traj`
![image](https://user-images.githubusercontent.com/82619264/169520487-eb679883-3b8b-4a08-966e-3e998540d392.png)


`velocities.traj`
![image](https://user-images.githubusercontent.com/82619264/169520512-1cd90cda-bd56-4b62-9b85-15cb142e8a4f.png)




## Abbreviations used in the MD program


_**a**_

_**b**_

_**c**_

_**d**_

_**e**_

_**f**_

_**g**_

_**h**_

_**i**_

_**j**_

_**k**_

_**l**_

_**m**_

_**n**_
- ntx:  coordinates, velocity, boxsize
- ntxi: initial ntx
- ntxo: final ntx
- ntt:  switch for temperature scaling;

ntt = 0 <-> SimulationType::constantEnergy (NVE ensemble)

ntt = 1 <-> SimulationType::constantTemperature (using the weak-coupling algorithm, a single scaling factor used for all atoms)

_**o**_

_**p**_

_**q**_

_**r**_

_**s**_

_**t**_

_**u**_

_**v**_

_**w**_

_**x**_

_**y**_

_**z**_