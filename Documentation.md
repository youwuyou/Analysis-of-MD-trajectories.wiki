This wiki contains the documentation of the student project “Analysis of MD trajectories”, which is a course project for the undergraduate course ⚗️ *[FS22 Statistical Physics and Computer Simulation [529-0483-00L]](https://gitlab.ethz.ch/stat-phys-cse-2022/chapters_4-5)* provided in FS22 at the ETHZ.

## Task Description


Main goal:   analysing a MD trajectory

### 💡Task 1: Formulae for averaging

Compute the “numerically not accurate formula” A) and the “accurate formula” with the help of partial sums in B2) in the MD program and compare the performance.


#### A).  Numerically not accurate formula

<img src="assets/Untitled.png" width="423.2" height="101.6" >

<img src="assets/Untitled%201.png" width="479.2" height="55.2" >


✅  only one sequential scan of the series of x_i value is needed



---

#### B1).  Numerically accurate formula

<img src="assets/Untitled%202.png" width="453.6" height="193.6" >



⚠️ looping through the series of x_i values is needed in order to

i).  determine the average <x>

ii).  compute the variance

---
#### B2). Numerically accurate formula   **[REVISED]**

- using partial sums for a sequential update algorithm

<img src="assets/Untitled%203.png" width="193.6" height="40.8" >


<img src="assets/Untitled%204.png" width="377.6" height="101.6" >


<img src="assets/Untitled%205.png" width="201.6" height="54.4" >



✅  only one sequential scan of the series of x_i values is needed




---

*BASED ON:      computation of fluctuations ⬇️*

<img src="assets/Untitled%206.png" width="339.2" height="74.4" >

<pre>













</pre>



### 💡 Task 2: Computation of correlation functions


#### Task 2.1: Compute the velocity auto correction function of the Lennard-Jones atoms using two different methods


i).  direct method *(VERSION 2: discrete)*

ii). FFT method *(VERSION 3.2)*

*where for the FFT method routines of a library such as [fftw](http://www.fftw.org/) should be used.*


#### Task 2.2:  Modify the MD program such that the atomic velocities are written to disk in a similar way as the atomic coordinates (trajectories) can be written to disk


#### Task 2.3:  Compare the performance of both methods as a function of the number of time frames N_{MD}


<pre>



</pre>

*Computation of the auto correlation function    ——   for quantity x(t)*




---
![Untitled](assets/Untitled%2010.png)

***Special case:***   x(t) is an atomic quantity

![Untitled](assets/Untitled%2011.png)
---



![Untitled](assets/Untitled%2012.png)

---

- Version 3:  faster version        based on convolution theorem
    - combining the discrete version with a fast Fourier transform (FFT) algorithm, the following formula can be obtained by some inverse transformations subsequently

    <img src="assets/Untitled%2013.png" width="624" height="56" >

    <img src="assets/Untitled%2014.png" width="691.2" height="186.888" >

    <img src="assets/Untitled%2015.png" width="843.2" height="323.2" >

    <img src="assets/Untitled%2016.png" width="847.2" height="382.4" >

    <img src="assets/Untitled%2017.png" width="859.2" height="402.4" >


**REFERENCE**

[On the computation of correlation functions.pdf](assets/On_the_computation_of_correlation_functions.pdf)
