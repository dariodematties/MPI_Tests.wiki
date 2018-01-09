## Results with GNU compiler and -O3 optimizations.

### Run time options

```
-f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=* -env OMP_PROC_BIND=true
```
* this option varies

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



## Scaling with threads

### 1 node, 1 thread

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (7.72207s), (22700kB)
  SuperSet::computeSuperSetAverage  computation = (7.72184s), (22620kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.59876e-05s), (22688kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 1 node, 2 threads

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=2 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.29855s), (22728kB)
  SuperSet::computeSuperSetAverage  computation = (4.29836s), (22648kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.38419e-05s), (22716kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 1 node, 3 threads

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=3 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (12.1265s), (24784kB)
  SuperSet::computeSuperSetAverage  computation = (12.1263s), (24704kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.71797e-05s), (24772kB)
=================================================================
IPL WARN> Wrong pinning option: default

```



### 1 node, 4 threads

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=4 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (15.3485s), (22760kB)
  SuperSet::computeSuperSetAverage  computation = (15.3483s), (22680kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.88486e-05s), (22748kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


## Now, scaling with ranks from the best performance obtained by means of scaling with threads

### 1 node, 2 threads

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=2 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.24957s), (22724kB)
  SuperSet::computeSuperSetAverage  computation = (4.24938s), (22644kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (22712kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 2 nodes, 2 threads

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 2 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=2 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.37139s), (13112kB)
  SuperSet::computeSuperSetAverage  computation = (4.25564s), (13020kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.115578s), (13096kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.36457s), (14912kB)
  SuperSet::computeSuperSetAverage  computation = (4.36356s), (14816kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.00272e-05s), (14892kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 4 nodes, 2 threads

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 4 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=2 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.38243s), (11044kB)
  SuperSet::computeSuperSetAverage  computation = (4.38228s), (10924kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.28882e-05s), (11000kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.37101s), (10992kB)
  SuperSet::computeSuperSetAverage  computation = (4.34471s), (10872kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.71661e-05s), (10952kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.38579s), (13048kB)
  SuperSet::computeSuperSetAverage  computation = (4.33942s), (12964kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.50204e-05s), (13032kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (4.38417s), (12884kB)
  SuperSet::computeSuperSetAverage  computation = (4.31841s), (12784kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (3.00407e-05s), (12864kB)
=================================================================
IPL WARN> Wrong pinning option: default

```










[Go home!!!](Home)
