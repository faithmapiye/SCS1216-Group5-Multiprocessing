MULTIPROCESSING THEORY RESEARCH
DEFINITION
Multiprocessing is the use of two or more processing units to perform computational tasks simultaneously. Large workloads can be broken down into smaller tasks and spread across multiple CPU cores resulting in a reduced execution time which then increases efficiency of the computer.
SERIAL vs PARALLEL PROCESSING

SERIAL	                                                      PARALLEL
Sequential execution of instructions	                       Simultaneous execution of instructions
Uses a single CPU core	                                     Spread across multiple CPU cores
Takes a relatively longer time to complete larger tasks	    Faster at completing larger tasks

There are 2 types of parallelism:
	Data parallelism: the same task is performed on different portions of a dataset simultaneously 
	Task parallelism: different tasks are executed simultaneously by different processing units
  
APPLICATION to ZIMRA

Multiprocessing would be useful in tax and customs-related data processing, where a large number of records may require validation and analysis. Large data sets could be sub-divided into smaller sets to allow for a more efficient workflow. 
Data parallelism would be particularly useful because the same processing operation can be applied to separate batches of tax, customs or trade records.

MEASURING MULTIPROCESSING PERFORMANCE

Multiprocessing can be measured using speedup, which compares how much faster a program runs with multiple workers against one. 
S =  T1⁄Tp
Where:  T1 - exertion time for one worker 
	Tp – execution time for multiple workers

LIMITATIONS

	Processing overhead: Creating and managing additional processes consumes time and resources.
	Load balancing: Unequal task distribution may cause some workers to finish earlier than others.
	Synchronisation: Workers sometimes need to coordinate their operations to prevent conflicting results.
	Communication costs: Exchanging information between processes can reduce performance.
	Memory consumption: Multiple processes may require additional memory 
  
REFERENCES

Gonnord, L., Henrio, L., Morel, L. and Radanne, G. (2023) 'A survey on parallelism and determinism', ACM Computing Surveys, 55(10), Article 210, pp. 1–28. Available at: https://doi.org/10.1145/3564529 (Accessed: 4 December 2026).
Rauber, T. and Rünger, G. (2023) Parallel Programming for Multicore and Cluster Systems. 3rd editon

