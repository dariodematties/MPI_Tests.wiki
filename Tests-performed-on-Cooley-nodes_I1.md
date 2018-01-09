## Results with Intel compiler and -O3 optimizations.

### Run time options

```
-f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1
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
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.77531s), (25420kB)
  SuperSet::computeSuperSetAverage  computation = (3.77513s), (25344kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.81198e-05s), (25408kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 2 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 2 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.89263s), (15732kB)
  SuperSet::computeSuperSetAverage  computation = (1.89151s), (15648kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000966072s), (15716kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.89264s), (13804kB)
  SuperSet::computeSuperSetAverage  computation = (1.89247s), (13716kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (13788kB)
=================================================================
IPL WARN> Wrong pinning option: default
```








### 4 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 4 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.97834s), (13636kB)
  SuperSet::computeSuperSetAverage  computation = (0.973244s), (13532kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00493121s), (13620kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.978313s), (13552kB)
  SuperSet::computeSuperSetAverage  computation = (0.961527s), (13456kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.71797e-05s), (13532kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.978355s), (11716kB)
  SuperSet::computeSuperSetAverage  computation = (0.969955s), (11636kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.90735e-05s), (11700kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.978408s), (11708kB)
  SuperSet::computeSuperSetAverage  computation = (0.978248s), (11616kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (11692kB)
=================================================================
IPL WARN> Wrong pinning option: default
```





### 8 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 8 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.768404s), (10780kB)
  SuperSet::computeSuperSetAverage  computation = (0.628586s), (10680kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.139691s), (10764kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.765288s), (12788kB)
  SuperSet::computeSuperSetAverage  computation = (0.608475s), (12696kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.28882e-05s), (12768kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.766771s), (12612kB)
  SuperSet::computeSuperSetAverage  computation = (0.766371s), (12520kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.5034e-05s), (12592kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.767274s), (12640kB)
  SuperSet::computeSuperSetAverage  computation = (0.629394s), (12536kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.137525s), (12620kB)
=================================================================

=================================================================
  Time/Memory log (rank: 4) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.768475s), (12716kB)
  SuperSet::computeSuperSetAverage  computation = (0.534959s), (12628kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.233132s), (12700kB)
=================================================================

=================================================================
  Time/Memory log (rank: 5) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.766814s), (12712kB)
  SuperSet::computeSuperSetAverage  computation = (0.567088s), (12612kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.199373s), (12696kB)
=================================================================

=================================================================
  Time/Memory log (rank: 6) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.766889s), (12720kB)
  SuperSet::computeSuperSetAverage  computation = (0.723748s), (12628kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.042804s), (12700kB)
=================================================================

=================================================================
  Time/Memory log (rank: 7) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (0.767394s), (12708kB)
  SuperSet::computeSuperSetAverage  computation = (0.534954s), (12608kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.232315s), (12692kB)
=================================================================
IPL WARN> Wrong pinning option: default
```

<hr>

[Go home!!!](Home)
