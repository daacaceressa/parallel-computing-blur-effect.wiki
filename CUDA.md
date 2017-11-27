CUDA(Compute Unified Device Architecture) is a parallel computing platform and application programming interface (API) model created by Nvidia designed to work with programming languages such as C, C++, and Fortran. It allows software developers and software engineers to use a CUDA-enabled graphics processing unit (GPU) for general purpose processing. The CUDA platform is a software layer that gives direct access to the GPU's virtual instruction set and parallel computational elements, for the execution of compute kernels.

In comparison to the other tools used for parallel computing (POSIX and OpenMP) this is the most advanced and hard to learn. This is compensated by the amount of threads that are available, in the CPU we have between 1 and 8 cores but in the GPU you have a wide range from 192 up to 2560 cores.

The CUDA code used in this practice is:

* `__global__` : This keyword indicates that this function will run in device instead of host.
* `blockDim.x` : This variable holds the amount of threads that will be runned in a block.
* `blockIdx.x` : This variable holds the index of the block.
* `threadIdx.x` : This variable holds the local index of the thread inside the block.
* `cudaMalloc()` : This function allocates the memory for the variable given in the global memory of the device.
* `cudaMemCpy()` : This function copies the information from host memory to device memory or from device to host.
* `cudaFree()` : This function frees the memory of the variable in the global memory of the device.
