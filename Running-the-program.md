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
