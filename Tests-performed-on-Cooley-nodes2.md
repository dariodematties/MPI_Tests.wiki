## Results with GNU compiler and -O3 optimizations.

### Run time options

```
-f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true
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
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (7.69654s), (22704kB)
  SuperSet::computeSuperSetAverage  computation = (7.69632s), (22624kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.59876e-05s), (22692kB)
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
SuperSet::computeSuperSetAverage = (7.67959s), (13096kB)
  SuperSet::computeSuperSetAverage  computation = (7.67594s), (13004kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00348496s), (13080kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (7.67187s), (15032kB)
  SuperSet::computeSuperSetAverage  computation = (7.671s), (14936kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.12193e-05s), (15012kB)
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
SuperSet::computeSuperSetAverage = (7.68819s), (13068kB)
  SuperSet::computeSuperSetAverage  computation = (7.67163s), (10904kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0163851s), (13048kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (7.68569s), (13020kB)
  SuperSet::computeSuperSetAverage  computation = (7.67645s), (10856kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.90735e-05s), (10936kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (7.70273s), (13032kB)
  SuperSet::computeSuperSetAverage  computation = (7.69727s), (12944kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.5974e-05s), (13012kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (7.69377s), (12956kB)
  SuperSet::computeSuperSetAverage  computation = (7.68801s), (12856kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (12936kB)
=================================================================
IPL WARN> Wrong pinning option: default

```

<hr>

[Go home!!!](Home)
