## Results with Intel compiler and -O3 optimizations.

### Run time options

```
-f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0
```

### Compiler

```
[demattie@cooleylogin1 MPI_Tests]$ icpc --version
icpc (ICC) 17.0.3 20170404
Copyright (C) 1985-2017 Intel Corporation.  All rights reserved.

```

### Use the following Compile-time flags

```
CFLAGS = -O3 -fopenmp -Wall -pedantic -std=c++11
```


### MPI version

```
[demattie@cooleylogin1 MPI_Tests]$ mpicc --version
gcc (GCC) 7.1.0
Copyright (C) 2017 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

```





### 1 node

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (31.181s), (26312kB)
  SuperSet::computeSuperSetAverage  computation = (31.1808s), (26236kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.40803e-05s), (26300kB)
=================================================================

```


### 2 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 2 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (9.12097s), (18072kB)
  SuperSet::computeSuperSetAverage  computation = (8.97381s), (17988kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.146985s), (18056kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (9.12097s), (14144kB)
  SuperSet::computeSuperSetAverage  computation = (9.12078s), (14056kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.31266e-05s), (14128kB)
=================================================================

```








### 4 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 4 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.52798s), (13976kB)
  SuperSet::computeSuperSetAverage  computation = (4.52781s), (13868kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.47955e-05s), (13940kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.52852s), (13916kB)
  SuperSet::computeSuperSetAverage  computation = (4.40725s), (13816kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.71797e-05s), (13892kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.52791s), (11912kB)
  SuperSet::computeSuperSetAverage  computation = (4.37609s), (11836kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.47955e-05s), (11896kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.52844s), (15984kB)
  SuperSet::computeSuperSetAverage  computation = (4.38871s), (15892kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.31266e-05s), (15968kB)
=================================================================

```





### 8 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 8 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.57011s), (12812kB)
  SuperSet::computeSuperSetAverage  computation = (0.567608s), (12724kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00237417s), (12796kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.570275s), (10720kB)
  SuperSet::computeSuperSetAverage  computation = (0.566661s), (10628kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.31266e-05s), (10700kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.569381s), (12576kB)
  SuperSet::computeSuperSetAverage  computation = (0.568649s), (12484kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (12556kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.570097s), (12772kB)
  SuperSet::computeSuperSetAverage  computation = (0.566947s), (10616kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00198007s), (10700kB)
=================================================================

=================================================================
  Time/Memory log (rank: 4) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.570098s), (12548kB)
  SuperSet::computeSuperSetAverage  computation = (0.540072s), (12464kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.029536s), (12532kB)
=================================================================

=================================================================
  Time/Memory log (rank: 5) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.570205s), (10648kB)
  SuperSet::computeSuperSetAverage  computation = (0.538851s), (10548kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0310571s), (10632kB)
=================================================================

=================================================================
  Time/Memory log (rank: 6) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.569583s), (12696kB)
  SuperSet::computeSuperSetAverage  computation = (0.540974s), (12608kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.028111s), (12680kB)
=================================================================

=================================================================
  Time/Memory log (rank: 7) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.569745s), (12688kB)
  SuperSet::computeSuperSetAverage  computation = (0.544811s), (12584kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0241082s), (12668kB)
=================================================================
```

<hr>

[Go home!!!](Home)
