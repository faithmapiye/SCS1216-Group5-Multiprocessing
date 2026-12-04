1. Scheduling
Definition: Scheduling is the operating system's process of deciding which ready process or thread receives CPU time and when it will run.
In a multiprocessor environment, the operating system must also determine which CPU core should execute a particular task.
The operating system may use either a shared ready queue or separate queues for different processors.
Effective scheduling minimises unnecessary waiting and helps keep processor cores busy.
Processor affinity can allow a task to remain on the same core, improving performance by reusing data already stored in that core's cache.
Relevance to the ZIMRA scenario: In this project, I considered how scheduling affects the processing of large numbers of tax or customs records. The way CPU time is allocated to worker threads influences how efficiently they progress through the workload. Effective scheduling helps ensure that available processor cores are utilised rather than remaining idle.
2. Load Balancing
Definition: Load balancing refers to distributing work across multiple processors or cores to avoid situations where some processors are overloaded while others have little to do.
The operating system can monitor processor workloads and shift tasks from heavily loaded processors to less busy ones.
Uneven work distribution may cause some workers to finish much earlier than others.
A balanced workload generally improves processor utilisation and reduces delays caused by slower workers.
Relevance to the ZIMRA scenario: I examined how work could be distributed among multiple workers during record processing. If four workers handle a batch of records, sharing the workload evenly can reduce the likelihood of one worker becoming a bottleneck. For instance, a batch of 400 similarly sized records could initially be divided into roughly 100 records per worker, although actual processing requirements may vary between records.
3. Synchronisation
Definition: Synchronisation is the coordination of concurrent processes or threads when they access shared data or resources, ensuring consistency and preventing conflicting updates.
Multiple workers may attempt to read or modify the same data simultaneously.
Race conditions can occur when the outcome depends on the timing or order of concurrent operations.
Techniques such as mutex locks, semaphores and atomic operations help control access to shared resources.
While synchronisation maintains correctness, excessive locking can reduce performance by forcing workers to wait.
Relevance to the ZIMRA scenario: I considered situations where several workers might need to update shared information, such as a count of completed records or combined totals. Without proper synchronisation, some updates could be lost, leading to inaccurate results. Appropriate coordination mechanisms are therefore necessary to maintain data integrity.
4. Processing Overhead
Definition: Processing overhead refers to the additional time and computing resources required to manage parallel execution rather than perform the primary processing task itself.
Creating, starting and managing workers consumes system resources.
Activities such as context switching, communication between workers, synchronisation and merging results add extra processing time.

How the four considerations fit the project

Consideration     	Main purpose	                                  Possible effect if poorly managed
Scheduling         	Decides which tasks run and when      	        Workers may wait unnecessarily
Load balancing	    Distributes tasks across processors	            Some workers may be overloaded while others are idle
Synchronisation    	Coordinates safe access to shared data	        Results may be incorrect or inconsistent
Overhead	          Accounts for the extra cost of parallel work  	More workers may produce little speed improvement

Workers may also spend time waiting for shared resources or for other workers to complete their tasks.
As a result, increasing the number of workers does not always produce a proportional improvement in performance.
Relevance to the ZIMRA scenario: In my analysis, I recognised that although using four workers may speed up record processing, additional overhead is introduced when distributing work and combining results. For this reason, the benchmark compares the actual execution times of 1, 2 and 4 workers to determine whether the added parallelism delivers a meaningful performance benefit.


References

Kulcu, S. (n.d.). Chapter 12: Multiprocessor Systems – Operating Systems Lecture Notes. https://sercankulcu.github.io/files/os/notes/Chapter_12_Multiprocessor_Systems_Lecture_Notes.html

Linux Kernel Documentation. (2024). CPUSETS. https://docs.kernel.org/6.7/admin-guide/cgroup-v1/cpusets.html

Microsoft Learn. (n.d.). Synchronization and Multiprocessor Issues. https://learn.microsoft.com/en-us/windows/win32/sync/synchronization-and-multiprocessor-issues

Linux Kernel Labs. (n.d.). Symmetric Multi-Processing. https://linux-kernel-labs.github.io/refs/heads/master/lectures/smp.html

Juhász, Z. (2014). Parallel Computing. University of Pannonia and University of Szeged. https://mik.uni-pannon.hu/docs/tananyagok/Parallel%20Computing.pdf
