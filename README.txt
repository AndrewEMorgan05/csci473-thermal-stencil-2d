================================================================================

CSCI 473 - Parallel & Distributed Computing

Project: Parallel 2D Thermal Stencil Diffusion

Authors: Andrew & Byron

Institution: Coastal Carolina University (Fall 2026)

================================================================================



1. OVERVIEW

--------------------------------------------------------------------------------

This project implements and benchmarks a 2D thermal diffusion solver using a

9-point equal-weight finite-difference stencil with fixed Dirichlet boundary

conditions and double buffering. Five implementations are provided and verified

for bit-exact numerical agreement against the serial baseline:



  - stencil-2d         : Single-threaded C baseline

  - stencil-2d-pth     : Shared-memory POSIX Threads (Pthreads)

  - stencil-2d-omp     : Shared-memory OpenMP parallel loops

  - stencil-2d-mpi     : Distributed-memory MPI with 1D row decomposition

  - stencil-2d-hybrid  : Hybrid MPI + OpenMP two-level parallelism



Helper utilities and Python scripts are included for grid generation, ASCII

inspection, correctness verification, automated benchmarking, plotting, and

heatmap animation.



2. DIRECTORY STRUCTURE

--------------------------------------------------------------------------------

csci473-thermal-stencil-2d/

├── code/

│   ├── Makefile                 # Builds all C/MPI/OpenMP/Pthreads binaries

│   ├── utilities.h              # Macros (BLOCK_LOW, IDX) and function decls

│   ├── utilities.c              # Binary grid I/O, timers, CLI arg parsing

│   ├── make-2d.c                # Generates initial binary grid (.dat)

│   ├── print-2d.c               # Prints binary grid values to stdout

│   ├── stencil-2d.c             # Serial 9-point stencil implementation

│   ├── stencil-2d-pth.c         # Pthreads implementation

│   ├── stencil-2d-omp.c         # OpenMP implementation

│   ├── stencil-2d-mpi.c         # MPI implementation

│   ├── stencil-2d-hybrid.c      # Hybrid MPI + OpenMP implementation

│   ├── check_correctness.py     # Cell-by-cell comparison against serial

│   ├── smoke_test.py            # Fast automated test suite (5x5 & 16x16)

│   ├── benchmark.py             # Full parameter sweep & timing harness

│   ├── plot_results.py          # Generates charts & summary CSVs from data

│   └── animate_heatmap.py       # Creates animated GIF heatmaps from .dat

├── data/                        # Benchmark CSV outputs and GIF animations

└── plots/                       # Generated performance plots and summaries



3. BUILD INSTRUCTIONS

--------------------------------------------------------------------------------

Prerequisites:

  - GCC with C99, Pthreads, and OpenMP support

  - OpenMPI or MPICH (mpicc, mpirun / mpiexec)

  - Python 3 with numpy, pandas, matplotlib, and pillow



To compile all executables from the code/ directory:

  cd code

  make clean && make



Compiler flags used:

  -O2 -g -Wall -Wextra -Wstrict-prototypes -std=gnu99 (-pthread, -fopenmp, -lm)



4. USAGE EXAMPLES

--------------------------------------------------------------------------------

A. Generate an Initial Grid (Left/Right walls = 1.0, Top/Bottom/Interior = 0.0):

  ./make-2d 2048 2048 grid_2048.dat



B. Run the Solvers (t = 2000 iterations, verbosity = 1 for timing breakdown):

  # Serial

  ./stencil-2d -t 2000 -i grid_2048.dat -o out_serial.dat -v 1



  # Pthreads (8 threads)

  ./stencil-2d-pth -t 2000 -p 8 -i grid_2048.dat -o out_pth.dat -v 1



  # OpenMP (8 threads)

  OMP_NUM_THREADS=8 ./stencil-2d-omp -t 2000 -p 8 -i grid_2048.dat -o out_omp.dat -v 1



  # MPI (8 processes)

  mpirun -np 8 ./stencil-2d-mpi -t 2000 -i grid_2048.dat -o out_mpi.dat -v 1



  # Hybrid MPI + OpenMP (4 MPI ranks x 2 OpenMP threads = 8 workers)

  mpirun -np 4 ./stencil-2d-hybrid -t 2000 -p 2 -i grid_2048.dat -o out_hybrid.dat -v 1



C. Verify Numerical Correctness:

  python3 check_correctness.py out_serial.dat out_mpi.dat --tolerance 1e-9



D. Run Automated Smoke Tests & Full Benchmarks:

  python3 smoke_test.py

  python3 benchmark.py --iterations 2000 --repeats 3 --sizes 512 1024 2048 --out ../data/benchmarks.csv



E. Generate Plots & Heatmap Animations:

  python3 plot_results.py ../data/benchmarks.csv --out ../plots

  python3 animate_heatmap.py out_serial.dat --out ../data/diffusion.gif --fps 6



5. BINARY FILE FORMAT (.dat)

--------------------------------------------------------------------------------

All grid files use a compact binary layout:

  - Bytes 0..3 : 32-bit signed integer `rows`

  - Bytes 4..7 : 32-bit signed integer `cols`

  - Bytes 8..N : `rows * cols` IEEE-754 double-precision (64-bit) floats in

                 row-major order.



6. KEY BENCHMARK SUMMARY (t = 2,000 ITERATIONS, MEAN OF 3 TRIALS)

--------------------------------------------------------------------------------

All 207 benchmark trials passed verification with max_abs_difference = 0.0.



  Grid Size   Best Configuration    T_total (s)   Serial (s)   Speedup   Efficiency

  ---------------------------------------------------------------------------------

  512x512     OpenMP (1x8)             0.28         1.18        4.24x      53.0%

  1024x1024   MPI (8x1)                0.71         4.50        6.34x      79.3%

  2048x2048   MPI (8x1)                2.98        17.98        6.03x      75.4%

  2048x2048   Hybrid (4x2)             3.59        17.98        5.01x      62.6%

  2048x2048   Pthreads (1x8)           3.67        17.98        4.90x      61.2%

  2048x2048   OpenMP (1x8)             3.72        17.98        4.83x      60.4%

================================================================================