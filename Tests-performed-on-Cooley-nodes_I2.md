## Results with Intel compiler and -O3 optimizations.

### Run time options

```
-f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true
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
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.82103s), (23496kB)
  SuperSet::computeSuperSetAverage  computation = (3.82085s), (23420kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.71797e-05s), (23484kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 2 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 2 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.77543s), (15720kB)
  SuperSet::computeSuperSetAverage  computation = (3.77461s), (15624kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000649929s), (15696kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.7755s), (13832kB)
  SuperSet::computeSuperSetAverage  computation = (3.77525s), (13740kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.90735e-05s), (13812kB)
=================================================================
IPL WARN> Wrong pinning option: default
```








### 4 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 4 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.79334s), (13836kB)
  SuperSet::computeSuperSetAverage  computation = (3.78862s), (11676kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00461006s), (13812kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.79583s), (13804kB)
  SuperSet::computeSuperSetAverage  computation = (3.7925s), (13708kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.31266e-05s), (13784kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.79321s), (13804kB)
  SuperSet::computeSuperSetAverage  computation = (3.78193s), (13724kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (3.00407e-05s), (13788kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.79587s), (13808kB)
  SuperSet::computeSuperSetAverage  computation = (3.79371s), (13708kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.09808e-05s), (13784kB)
=================================================================
IPL WARN> Wrong pinning option: default
```


<hr>

[Go home!!!](Home)
