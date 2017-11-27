The Portable Operating System Interface (POSIX) is a family of standards specified by the IEEE Computer Society for maintaining compatibility between operating systems. The C POSIX library is a specification of a C standard library for POSIX systems. It was developed at the same time as the ANSI C standard. Some effort was made to make POSIX compatible with standard C; POSIX includes additional functions to those introduced in standard C.

The POSIX part of this project is the most low level form of parallelism we can achieve. By using the pthread library we are able to use different functions for creating and managing threads.

The functions used in this project are:

* `pthread_create`: This function is used to create a new thread
* `pthread_join`: This function suspends execution of the calling thread until the target thread terminates, unless the target thread has already terminated.