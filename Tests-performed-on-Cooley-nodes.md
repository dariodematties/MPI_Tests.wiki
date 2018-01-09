## Results with GNU compiler and -O3 optimizations.

### Run time options

```
-f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0
```

### Compiler

```
[demattie@cooleylogin1 MPI_Tests]$ g++ --version
g++ (GCC) 7.1.0
Copyright (C) 2017 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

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
SuperSet::computeSuperSetAverage = (35.0256s), (22880kB)
  SuperSet::computeSuperSetAverage  computation = (35.0254s), (22800kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.47955e-05s), (22868kB)
=================================================================

```


### 2 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 2 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (9.82666s), (13168kB)
  SuperSet::computeSuperSetAverage  computation = (9.82643s), (13068kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.7895e-05s), (13140kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (9.82681s), (13124kB)
  SuperSet::computeSuperSetAverage  computation = (9.55676s), (13032kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.59876e-05s), (13108kB)
=================================================================

```








### 4 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 4 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.41409s), (13076kB)
  SuperSet::computeSuperSetAverage  computation = (3.332s), (10924kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0819201s), (13060kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.41352s), (11000kB)
  SuperSet::computeSuperSetAverage  computation = (3.35647s), (10900kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (10980kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.41405s), (12900kB)
  SuperSet::computeSuperSetAverage  computation = (3.27612s), (12820kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.31266e-05s), (12884kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.41347s), (13028kB)
  SuperSet::computeSuperSetAverage  computation = (3.4133s), (12932kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.09808e-05s), (13012kB)
=================================================================

```





### 8 nodes

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 8 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.14381s), (11896kB)
  SuperSet::computeSuperSetAverage  computation = (1.14202s), (11804kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00162601s), (11880kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.14276s), (12004kB)
  SuperSet::computeSuperSetAverage  computation = (1.14238s), (11908kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.90735e-05s), (11984kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.14283s), (12032kB)
  SuperSet::computeSuperSetAverage  computation = (1.14004s), (11936kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0023911s), (12012kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.14303s), (9988kB)
  SuperSet::computeSuperSetAverage  computation = (1.14117s), (9880kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00153589s), (9968kB)
=================================================================

=================================================================
  Time/Memory log (rank: 4) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.14387s), (11980kB)
  SuperSet::computeSuperSetAverage  computation = (1.06359s), (11892kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0799241s), (11964kB)
=================================================================

=================================================================
  Time/Memory log (rank: 5) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.14284s), (11932kB)
  SuperSet::computeSuperSetAverage  computation = (1.05872s), (11828kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.083925s), (11916kB)
=================================================================

=================================================================
  Time/Memory log (rank: 6) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.14278s), (11800kB)
  SuperSet::computeSuperSetAverage  computation = (1.05986s), (11704kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0827661s), (11780kB)
=================================================================

=================================================================
  Time/Memory log (rank: 7) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.14312s), (11772kB)
  SuperSet::computeSuperSetAverage  computation = (1.0626s), (11668kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.080394s), (11756kB)
=================================================================
```

<hr>

[Go home!!!](Home)
