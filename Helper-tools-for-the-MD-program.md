## Helpful Commands
### a). Background jobs
<img src="https://user-images.githubusercontent.com/82619264/164934284-111ee5de-83a8-4430-b84c-324c5394663f.png" height="131.2" width="726.4">





## Helpful Scripts

### i). `energy.py` 
- locates under the `/scripts` directory
- used for extracting energy trajectories without additional information printed
```
// Usage: printing energies at each step into the energiesfile 
$ mdatom [input files] > outputfile
$ energy.py outputfile > energiesfile
```

```
OUTPUT FORMAT:

STEP TIME E-TOTAL E-KINETIC E-POTENTIAL VIRIAL PRESSURE SCALE-T
```


### ii). `gr.py` 
- useful output format for gnuplot or xmgrace

```
// printing all pairs of distance and corresponding radial distribution into the radialdistrifile
$ gr.py outputfile > radialdistrifile
```
```
OUTPUT FORMAT:

R g(R)
```


## Other helpful tools possible (TODO): 
  * post-processing tools
  * smarter input generation tools
  * easy-to-use graphical front end 
