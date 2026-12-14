# Benchmarks

This page contains benchmarking results for the Kelvin2 system.

## Intel Data Center GPU Max 1100

This section compares the Intel Data Center GPU Max 1100 (labelled I1100 in the plots) with the NVIDIA V100, A100 and H100 GPUs on Kelvin2. The training scripts may be found [here](https://github.com/stevencousens/kelvin2-gpu-performance-tests){target=_blank}

### Benchmark 1: Matrix Multiply (PyTorch)

#### Method
- Multiply two 8192x8192 matrices using PyTorch
- Run multiple iterations and measure execution time
- Convert throughput to TFLOPS

#### Results

![Matrix Multiply Results](assets/benchmarking/matmul-results-1.png){ style="height:600px;" }

| Precision | V100 | A100 | H100 | Max 1100 |
|-|-|-|-|-|
| FP16 (TFLOPS) | 93.86 | 267.86 | 785.34 | 215.94 |
| FP32 (TFLOPS) | 13.85 | 19.06 | 51.73 | 22.10 |
| FP64 (TFLOPS) | 6.96 | 19.35 | 55.44 | 14.90 |

### Benchmark 2: Convolutional Neural Network (PyTorch)

#### Method

- Run a standard ResNet‑50 training loop on each GPU
- Use synthetic image data created directly on the GPU
- Measure end‑to‑end training throughput (images/sec)
- Use automatic mixed precision (AMP)

#### Results

![CNN Results](assets/benchmarking/cnn-results-1.png){ style="height:300px;" }

### Benchmark 3: Molecular Dynamics Simulation (GROMACS)

#### Method

- Use a standard benchmark from [https://www.mpinat.mpg.de/grubmueller/bench](https://www.mpinat.mpg.de/grubmueller/bench){target=_blank}
- BenchPEP-h: 12M atoms, Peptides in water, 2 fs time step, h-bonds constrained

#### Results

![GROMACS BenchPEP-h results](assets/benchmarking/gromacs-results-1.png){ style="height:300px;" }

## AMD MI300X

This section compares the AMD Instinct MI300X with the NVIDIA V100, A100 and H100 GPUs on Kelvin2.

### Benchmark 1: Molecular Dynamics Simulation (GROMACS)

#### Method

- Use a standard benchmark from [https://www.mpinat.mpg.de/grubmueller/bench](https://www.mpinat.mpg.de/grubmueller/bench){target=_blank}
- BenchPEP-h: 12M atoms, Peptides in water, 2 fs time step, h-bonds constrained 

#### Results

- Notice the speedup from using GROMACS's thread-MPI to the full MPI implementation
  
![GROMACS BenchPEP-h results](assets/benchmarking/Screenshot%202026-05-05%20at%2012.23.39.png){ style="height:500px;" }

### Benchmark 2: NAMD

#### Method

- Use a standard benchmark from [https://www.ks.uiuc.edu/Research/namd/benchmarks/previous_benchmarks.html](https://www.ks.uiuc.edu/Research/namd/benchmarks/previous_benchmarks.html){target=_blank}
-  STMV 1.06M atom benchmark

#### Results

![NAMD STMV benchmark results](assets/benchmarking/Screenshot%202026-05-05%20at%2012.24.11.png){ style="height:300px;" }
