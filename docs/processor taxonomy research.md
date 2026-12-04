 SCS1216 Group 5: Beating the Deadline
Theory: Processor Taxonomy

Flynn's taxonomy (Flynn, 1966; 1972) classifies systems by the number of
instruction streams and data streams they process at once:

-SISD:
 one instruction stream, one data stream (a serial processor).
-SIMD:
one instruction applied to many data items (vector units, GPUs).
- MISD:
several instructions on one data stream (rare).
- MIMD:
several processors, each running its own instructions on its
  own data (multi-core CPUs, clusters).
MIMD systems are further divided by memory: 
shared memory (e.g. SMP,NUMA) 
distributed memory** (message passing, e.g. clusters).

 Relevance to this project
- The 1-worker baseline behaves like **SISD**: records are processed serially.
- The 2- and 4-worker runs on one laptop fit **MIMD on a shared-memory
  multicore system**. Each worker process runs its own instruction stream
  on a different chunk of the data.
- All workers run the same program on different data (SPMD, a programming
  model within MIMD).
- SIMD (vectorised/GPU processing) is not what we benchmark.
- Speedup (T1/Tp) is limited by process start-up, data splitting,
  result combining and OS scheduling, so more workers are not always faster.

 References
- Flynn, M. J. (1966). Very high-speed computing systems. *Proceedings of
  the IEEE*, 54(12).
- Flynn, M. J. (1972). Some computer organizations and their effectiveness.
  *IEEE Transactions on Computers*, C-21(9).
- Stallings, W. *Computer Organization and Architecture* [ 8thedition, 2010].
