Parallel computing is a type of computation in which many calculations or the execution of processes are carried out simultaneously. Large problems can often be divided into smaller ones, which can then be solved at the same time. Parallelism has been employed for many years, mainly in high-performance computing, but interest in it has grown lately due to the physical constraints preventing frequency scaling (increasing a processor's frequency so as to enhance the performance of the system containing the processor in question). As power consumption (and consequently heat generation) by computers has become a concern in recent years, parallel computing has become the dominant paradigm in computer architecture, mainly in the form of multi-core processors.

Parallel computing is closely related to concurrent computing though the two are distinct: it is possible to have parallelism without concurrency.In parallel computing, a computational task is typically broken down in several, often many, very similar subtasks that can be processed independently and whose results are combined afterwards, upon completion. In contrast, in concurrent computing, the various processes often do not address related tasks; when they do, as is typical in distributed computing, the separate tasks may have a varied nature and often require some inter-process communication during execution.

Optimally, the speedup from parallelization would be linear—doubling the number of processing elements should halve the runtime, and doubling it a second time should again halve the runtime. However, very few parallel algorithms achieve optimal speedup. Most of them have a near-linear speedup for small numbers of processing elements, which flattens out into a constant value for large numbers of processing elements.

The potential speedup of an algorithm on a parallel computing platform is given by Amdahl's law

![f1]

$S_{p}(n)=\frac{1}{f-\frac{1-f}{p}}$

In which: 
* ![f2] is the speed up obtained in the parallel program execution.
* ![f3] is the part of the code that will be executed in a secuencial way.
* ![f4] is the number of processors.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=S_{p}(n)=\frac{1}{f-\frac{1-f}{p}}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=S_{p}
[f1]: http://chart.apis.google.com/chart?cht=tx&chl=f
[f1]: http://chart.apis.google.com/chart?cht=tx&chl=p