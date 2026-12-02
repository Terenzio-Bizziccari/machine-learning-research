# Performance Analysis and Numerical Kernels

Performance models, hardware-counter profiling, and efficient implementations of numerical kernels.

[Parent topic](../README.md) · [All topics](../../../README.md)

## Resources

### [Top-down Microarchitecture Analysis Method](https://www.intel.com/content/www/us/en/docs/vtune-profiler/cookbook/2024-1/top-down-microarchitecture-analysis-method.html)

Intel · 2024 · Intel VTune Profiler Performance Analysis Cookbook

- **Type:** Technical article
- **Tags:** `hardware-counters`, `cpu-profiling`, `performance-analysis`

Shows how to use processor counters in Intel VTune to separate front-end, back-end, and speculation bottlenecks and prioritize what to investigate.

### [Goto's algorithm and BLIS](https://www.cs.utexas.edu/~flame/laff/pfhp/week3-goto.html)

Robert van de Geijn, Margaret Myers, Devangi Parikh · 2021 · LAFF-On Programming for High Performance

- **Type:** Course notes
- **Tags:** `matrix-multiplication`, `blas`, `cache-blocking`

Explains how GotoBLAS and BLIS organize matrix multiplication around packing, cache blocking, and a reusable microkernel.

### [Roofline: An Insightful Visual Performance Model for Multicore Architectures](https://doi.org/10.1145/1498765.1498785)

Samuel Williams, Andrew Waterman, David Patterson · 2009 · Communications of the ACM

- **Type:** Journal article
- **Access:** [PDF](https://escholarship.org/content/qt78h8v7mr/qt78h8v7mr.pdf)
- **Versions:** [LBNL technical report](https://escholarship.org/content/qt5tz795vq/qt5tz795vq.pdf)
- **Tags:** `roofline-model`, `memory-bandwidth`, `performance-modeling`

Relates attainable kernel throughput to operational intensity, peak compute throughput, and memory bandwidth. The model helps identify whether faster computation or reduced data movement would improve a kernel.
