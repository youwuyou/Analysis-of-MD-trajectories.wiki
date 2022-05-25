# PART I: Running the MD program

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
There are already: 


`coords.final`
![image](https://user-images.githubusercontent.com/82619264/169520475-302d01d7-6750-4f4a-90bc-67f9981bfbe9.png)


`coords.traj`
![image](https://user-images.githubusercontent.com/82619264/169520487-eb679883-3b8b-4a08-966e-3e998540d392.png)

Additionally we extended our program by integrating a calculator into the MD program, with functionalities such as calculating the velocities during each stepping using two different formulas (accurate and not-accurate ones). This can be set by the "setmode" member method.

`velocities.traj`
![image](https://user-images.githubusercontent.com/82619264/169520512-1cd90cda-bd56-4b62-9b85-15cb142e8a4f.png)



# PART II: Post-processing the property trajectories

- we used two methods to compute the correlation function, one is the direct [O(n^2)] and the other is the FFT method [O(NlogN)]

- in order to be able to post-process the velocities during the MD program, all data related has to be stored. 

STEP 0: make sure the `writeOutVelocityCwise` method is called for outputting the wanted property (velocities here since we analyze the VAC), run the MD program.

STEP 1: extract the data from the output files of the 3 direction components (x/y/z) separately and store then in a long vector each

STEP 2: use the mapping function of Eigen to reshape the obtained 3 vectors into 3 matrices X, Y, Z.

STEP 3: Initialize a big data matrix "Mat" using the obtained X, Y, Z matrices.


![image](https://user-images.githubusercontent.com/82619264/170288154-04b627e4-39b6-4d4c-b70c-a3315a0c2383.png)



