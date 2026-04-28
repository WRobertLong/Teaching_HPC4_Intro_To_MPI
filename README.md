# HPC4: Introduction to MPI in C

Welcome to the **HPC4_Intro_To_MPI** repository. This project contains the C source code and educational materials originally used for the "Introduction to Parallel Programming with MPI" course (January 23, 2020).

## 🎯 Course Overview

This repository serves as a practical introduction to distributed-memory parallel programming using the Message Passing Interface (MPI). The provided C examples are designed to help students and developers transition from serial programming to parallel execution in High-Performance Computing (HPC) environments.

### Key Concepts Covered:
* **MPI Basics:** Environment initialization, finalization, process ranks, and communicator sizing.
* **Point-to-Point Communication:** Blocking sends/receives (`MPI_Send`, `MPI_Recv`) and message tagging.
* **Non-Blocking Communication:** Asynchronous message passing (`MPI_Isend`, `MPI_Irecv`) to overlap computation with communication.
* **Collective Operations:** Efficient group communication including `MPI_Bcast`, `MPI_Scatter`, `MPI_Gather`, `MPI_Reduce`, and `MPI_Allreduce`.

## 📂 Repository Structure

*(Note: Adjust the file names below to match the exact contents of your repository)*

```text
HPC4_Intro_To_MPI/
├── 01_hello_world.c       # Basic MPI initialization and rank printing
├── 02_ping_pong.c         # Point-to-point communication example
├── 03_collectives.c       # Demonstrating broadcast and scatter/gather
├── 04_pi_calc.c           # Parallel calculation of Pi using MPI_Reduce
└── README.md
```

## ⚙️ Prerequisites

To compile and execute the code in this repository, you will need:
* A standard C compiler (e.g., `gcc`, `icc`)
* An MPI implementation installed on your system (such as [OpenMPI](https://www.open-mpi.org/) or [MPICH](https://www.mpich.org/))
* Access to an HPC cluster, or a local Linux/macOS environment configured with MPI.

## 🚀 Getting Started

### 1. Compilation
MPI programs in C are compiled using the `mpicc` wrapper. This wrapper automatically links the necessary MPI libraries to your executable.

```bash
# Example: Compiling a basic MPI program
mpicc -o hello_world 01_hello_world.c
```

### 2. Execution
Run the compiled executable using `mpirun` or `mpiexec`. You must specify the number of parallel processes you wish to launch using the `-n` or `-np` flag.

```bash
# Example: Executing with 4 parallel processes
mpirun -n 4 ./hello_world
```

*Note for HPC Users: If you are running these examples on an HPC cluster managed by a job scheduler (like Slurm or PBS), do not run `mpirun` directly on the login node. Instead, submit a batch script allocating the necessary compute nodes.*

## 📖 Additional Resources
* [MPI 3.1 Standard Documentation](https://www.mpi-forum.org/docs/)
* [Lawrence Livermore National Laboratory (LLNL) MPI Tutorial](https://hpc.llnl.gov/training/tutorials/mpi)

## 🤝 Contributing
If you spot an issue with the code or want to propose a new exercise, feel free to open an issue or submit a pull request!
