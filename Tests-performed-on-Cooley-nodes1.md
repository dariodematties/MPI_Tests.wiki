## Results with GNU compiler and -O3 optimizations.

### Run time options

```
-f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1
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
[demattie@cc009 MPI_Tests]$ mpiexec -n 1 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (7.67523s), (22696kB)
  SuperSet::computeSuperSetAverage  computation = (7.67488s), (22616kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (9.39369e-05s), (22684kB)
=================================================================
IPL WARN> Wrong pinning option: default

```


### 2 nodes

```
[demattie@cc009 MPI_Tests]$ mpiexec -n 2 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.84032s), (14916kB)
  SuperSet::computeSuperSetAverage  computation = (3.83768s), (14828kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00249505s), (14900kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (3.84032s), (13028kB)
  SuperSet::computeSuperSetAverage  computation = (3.84007s), (12936kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (3.69549e-05s), (13012kB)
=================================================================
IPL WARN> Wrong pinning option: default

```








### 4 nodes

```
[demattie@cc009 MPI_Tests]$ mpiexec -n 4 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (2.06978s), (12876kB)
  SuperSet::computeSuperSetAverage  computation = (2.04485s), (12780kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0247991s), (12860kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (2.06974s), (13008kB)
  SuperSet::computeSuperSetAverage  computation = (2.05778s), (12908kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.40803e-05s), (12988kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (2.06975s), (10944kB)
  SuperSet::computeSuperSetAverage  computation = (2.01723s), (10860kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (5.10216e-05s), (10928kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (2.06972s), (12812kB)
  SuperSet::computeSuperSetAverage  computation = (2.06959s), (12716kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.78814e-05s), (12796kB)
=================================================================
IPL WARN> Wrong pinning option: default

```





### 8 nodes

```
[demattie@cc009 MPI_Tests]$ mpiexec -n 8 -f $COBALT_NODEFILE -env MV2_ENABLE_AFFINITY=0 -env OMP_NUM_THREADS=1 ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.1639s), (12064kB)
  SuperSet::computeSuperSetAverage  computation = (1.16375s), (11976kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.31266e-05s), (12048kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.16357s), (9980kB)
  SuperSet::computeSuperSetAverage  computation = (1.14381s), (9884kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.19345e-05s), (9960kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.16395s), (12048kB)
  SuperSet::computeSuperSetAverage  computation = (1.14158s), (11952kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00263596s), (12028kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.16355s), (11868kB)
  SuperSet::computeSuperSetAverage  computation = (1.14564s), (11748kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (2.40803e-05s), (11836kB)
=================================================================

=================================================================
  Time/Memory log (rank: 4) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.16418s), (11960kB)
  SuperSet::computeSuperSetAverage  computation = (1.05377s), (11868kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0924931s), (11944kB)
=================================================================

=================================================================
  Time/Memory log (rank: 5) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.16359s), (11932kB)
  SuperSet::computeSuperSetAverage  computation = (1.07392s), (11828kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.071806s), (11916kB)
=================================================================

=================================================================
  Time/Memory log (rank: 6) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.16457s), (9908kB)
  SuperSet::computeSuperSetAverage  computation = (1.06996s), (9812kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0766828s), (9888kB)
=================================================================

=================================================================
  Time/Memory log (rank: 7) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (1.16366s), (11784kB)
  SuperSet::computeSuperSetAverage  computation = (1.07341s), (11680kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.0725269s), (11768kB)
=================================================================

```

<hr>

[Go home!!!](Home)
