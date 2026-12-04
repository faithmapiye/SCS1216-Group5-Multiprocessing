SYMMETRIC MULTIPROCESSING (SMP) RESEARCH

Symmetric Processising (SMP)
Is a computer system that uses two or more processors or processing cores that share the same main memory and operating system.
Each processor can perform tasks while the operating system manages how it works.
It allows a computer to perform different tasks at the same time and is useful when dealing with large amounts of information because work can be shared between available processors.

How Symmetric Multiprocessing works
In an SMP system the operating system distributes tasks among available processors or cores. Each processor can work on a different part of the task and the result can later be combined. 

For example, imagine ZIMRA has 2000 records that have to be processed. So instead of a single processor dealing with all the records the work is divided amongst the processors



This means that multiple processors can share the work instead of one processor handling everything. However the operating system must coordinate the tasks to avoid conflicts when processors access shared resources.

Main Characteristics of SMP
Shared memory: all processors can access the same memory
Shared operating system: processors operate under one operating system
Equal status: processors have equal status and can perform tasks
Work sharing: tasks can be distributed amongst available processors
Synchronization: processors must coordinate their activities when accessing shared resources.

Differences between Symmetric and Asymmetric Multiprocessing
SMP
AMP
All processors have equal status
Processors have different responsibilities
Processors share an operating system and memory
One processor may control or coordinate the other processors
Tasks can be distributed amongst available processors
Tasks are assigned according to the responsibilities of each processors
Processors can perform similar types of work
Processors may perform different functions

 
Advantages of SMP
Improved performance - multiple processors can work on different parts at the same time
Workload sharing - the os can distribute tasks amongst available processors
Better multitasking - different tasks can run at the same time
Efficient resource sharing - processors can access shared memory and other common resources.

Disadvantages of SMP
Synchronization - processors must coordinate their activities to avoid interfering when accessing data
Memory management - shared memory must be managed well so that the processors work with consistent information
Processing overhead - dividing tasks and combining the results takes additional time
Performance limitation - adding more processors does not always make a program faster especially when the tasks cannot be divided or when processors spend time waiting for one another 

Importance of SMP to our project
It helps elaborate how multiple processors or cores can share and work when processing large amounts of records. Our group will use a benchmark to compare the processing time of 1, 2 and 4 workers using the same batch of public records. 1 Worker acts as the starting point, 2 Workers tests whether sharing work between two workers reduces processing time and 4 Workers test whether they can improve the processing time further. The results will help us understand whether multiple workers can improve performance processing.
However we cannot assume that using more workers will always be faster because dividing and coordinating work can introduce overhead.

References…
AMD (2024) Zynq UltraScale+ MPSoC Software Developer Guide (UG1137): Asymmetric Multiprocessing
Arm (n.d.) ARM Cortex-A Series Programmer’s Guide: Symmetric Multi-processing
Stallings, W. (2022) Computer Organization and Architecture. 11th edn. Global Edition. Pearson.
AMD (2024) Versal Adaptive SoC System Developers Guide (UG1304): Symmetric Multiprocessing.
National University of Science and Technology SCS1216 - Computer Organization and Architecture: Course Outline. Department of Computer Science.
Chat-gpt
