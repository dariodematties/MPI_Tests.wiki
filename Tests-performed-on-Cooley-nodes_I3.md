## Results with GNU compiler and -O3 optimizations.

### Run time options

```
-f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=* -env OMP_PROC_BIND=true
```
* this option varies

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



## Scaling with threads

### 1 node, 1 thread

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.75491s), (23496kB)
  SuperSet::computeSuperSetAverage  computation = (3.75459s), (23420kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000133991s), (23484kB)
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
SuperSet::computeSuperSetAverage = (19.9963s), (23608kB)
  SuperSet::computeSuperSetAverage  computation = (19.9961s), (23532kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.7895e-05s), (23596kB)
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
SuperSet::computeSuperSetAverage = (35.5133s), (25700kB)
  SuperSet::computeSuperSetAverage  computation = (35.5131s), (25624kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.40803e-05s), (25688kB)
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
SuperSet::computeSuperSetAverage = (34.6649s), (23724kB)
  SuperSet::computeSuperSetAverage  computation = (34.6647s), (23648kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.97887e-05s), (23712kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


## Now, scaling with ranks from the best performance obtained by means of scaling with threads

### 1 node, 1 thread

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.77221s), (23496kB)
  SuperSet::computeSuperSetAverage  computation = (3.77205s), (23420kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.09808e-05s), (23484kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 2 nodes, 1 thread

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 2 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.77743s), (15724kB)
  SuperSet::computeSuperSetAverage  computation = (3.77696s), (15628kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000283003s), (15700kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.77747s), (13832kB)
  SuperSet::computeSuperSetAverage  computation = (3.77723s), (13740kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (13812kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 4 nodes, 1 thread

```
[demattie@cc013 MPI_Tests]$ mpiexec -n 4 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 -env OMP_PROC_BIND=true ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.78722s), (13852kB)
  SuperSet::computeSuperSetAverage  computation = (3.7558s), (11684kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.031198s), (13832kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.78861s), (13644kB)
  SuperSet::computeSuperSetAverage  computation = (3.78767s), (13544kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (13620kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.79706s), (13804kB)
  SuperSet::computeSuperSetAverage  computation = (3.78637s), (13716kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.88351e-05s), (13780kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.78868s), (11732kB)
  SuperSet::computeSuperSetAverage  computation = (3.76779s), (11636kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.31266e-05s), (11712kB)
=================================================================
IPL WARN> Wrong pinning option: default

```










[Go home!!!](Home)
