## FFTW library
an efficient FFT library written in C and OCaml, directly callable from C++


## Download and setup
STEP 0: Download the tar file named `fftw-3.3.10.tar.gz` from the [official site](https://www.fftw.org/download.html)

STEP 1: unzip the tar file using `tar zxvf filename`

STEP 2: `cd fftw-3.3.10`

STEP 3: run the configure file `./configure`
(see more information: `./configure --help`)

STEP 4: run the following commands

`make`

`sudo su`

`make install`

=> now we should be able to see `libfftw3.a` and some other files under `usr/local/lib` (Ubuntu)


## Using the library

:books: include `fftw3.h` in the source files when using the lib

### Option 1: explicitly linking against the lib
`g++ -o fftw_example main.cpp -lfftw3` 

_What does the flag -l<libname> do?_

- “-l<libName>”: Makes compiler search the library <lib name> for unresolved names when linking




## Basic library routines
TODO
