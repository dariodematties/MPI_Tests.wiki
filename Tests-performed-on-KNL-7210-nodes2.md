## Results with Intel compiler -O3 and -xmic-avx512


### Compiler

```
[srizzi@jlselogin1 MPI_Tests]$ icpc --version
icpc (ICC) 18.0.0 20170811
Copyright (C) 1985-2017 Intel Corporation.  All rights reserved.
```

### MPI version

```
[srizzi@jlselogin1 MPI_Tests]$ mpiicpc --version
icpc (ICC) 18.0.0 20170811
Copyright (C) 1985-2017 Intel Corporation.  All rights reserved.
```

### 1 node

```
[srizzi@knl04 MPI_Tests]$ mpiexec -n 1  ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (82.4751s), (70752kB)
  SuperSet::computeSuperSetAverage  computation = (82.473s), (70688kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000128984s), (70752kB)
=================================================================
```

### 2 nodes

```
[srizzi@knl05 MPI_Tests]$ mpiexec -n 2 -ppn 1 -f $COBALT_NODEFILE ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (40.7209s), (89288kB)
  SuperSet::computeSuperSetAverage  computation = (34.7814s), (89052kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (5.93826s), (89288kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (40.7189s), (91468kB)
  SuperSet::computeSuperSetAverage  computation = (40.717s), (91364kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000247002s), (91468kB)
=================================================================
```

### 4 nodes

```
[srizzi@knl04 MPI_Tests]$ mpiexec -n 4 -ppn 1 -f $COBALT_NODEFILE ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (19.6816s), (88428kB)
  SuperSet::computeSuperSetAverage  computation = (16.4799s), (88324kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (3.20029s), (88428kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (19.6793s), (88320kB)
  SuperSet::computeSuperSetAverage  computation = (19.6773s), (88252kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000273943s), (88320kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (19.6797s), (87360kB)
  SuperSet::computeSuperSetAverage  computation = (17.2139s), (87128kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00412488s), (87360kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (19.6814s), (87352kB)
  SuperSet::computeSuperSetAverage  computation = (16.4875s), (87092kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000118017s), (87092kB)
=================================================================
```

### 8 nodes

```
[srizzi@knl08 MPI_Tests]$ mpiexec -n 8 -ppn 1 -f $COBALT_NODEFILE ./Test 100 10000 100 4.4
Average is: 4.4

=================================================================
  Time/Memory log (rank: 0) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (10.0389s), (86320kB)
  SuperSet::computeSuperSetAverage  computation = (8.44468s), (86080kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (1.59274s), (86320kB)
=================================================================

=================================================================
  Time/Memory log (rank: 1) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (10.0388s), (86832kB)
  SuperSet::computeSuperSetAverage  computation = (8.35875s), (86728kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00917912s), (86728kB)
=================================================================

=================================================================
  Time/Memory log (rank: 2) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (10.0384s), (84276kB)
  SuperSet::computeSuperSetAverage  computation = (8.51413s), (84036kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000114918s), (84276kB)
=================================================================

=================================================================
  Time/Memory log (rank: 3) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (10.0381s), (86848kB)
  SuperSet::computeSuperSetAverage  computation = (10.0361s), (86748kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000252008s), (86748kB)
=================================================================

=================================================================
  Time/Memory log (rank: 4) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (10.0381s), (88644kB)
  SuperSet::computeSuperSetAverage  computation = (9.29755s), (88520kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000365973s), (88644kB)
=================================================================

=================================================================
  Time/Memory log (rank: 5) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (10.0389s), (88068kB)
  SuperSet::computeSuperSetAverage  computation = (7.7368s), (87816kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000110149s), (88068kB)
=================================================================

=================================================================
  Time/Memory log (rank: 6) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (10.0388s), (87780kB)
  SuperSet::computeSuperSetAverage  computation = (7.59388s), (87780kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.00011301s), (87780kB)
=================================================================

=================================================================
  Time/Memory log (rank: 7) 
  -------------------------------------------------------------
SuperSet::computeSuperSetAverage = (10.039s), (86240kB)
  SuperSet::computeSuperSetAverage  computation = (7.68425s), (85992kB)
  SuperSet::computeSuperSetAverage Inter-process comunication = (0.000113964s), (86240kB)
=================================================================
```

<hr>

[Go home!!!](Home)
