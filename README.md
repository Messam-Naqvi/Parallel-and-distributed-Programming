# Parallel and distributed programming exercises

Coursework. `Parallel Computing.ipynb` has two short exercises, written to run in Google Colab.

1. **MPI broadcast** (`mpi4py`). Rank 0 broadcasts a value to all other ranks with `comm.bcast`, the ranks synchronise on a barrier, and `MPI.Wtime()` measures the elapsed time. In the saved output the broadcast of the integer 42 took about 9e-5 seconds. The saved run is a single process, so it does not show a speed-up; run it with `mpiexec -n 4 python script.py` outside the notebook to see multiple ranks.
2. **Parallel bubble sort** with Numba (`@jit(parallel=True)` and `prange`) on a 10-element array, as the notebook's stand-in for an OpenMP-style exercise.

The second exercise is a demonstration rather than a correct parallel sort. Bubble sort's outer-loop iterations depend on each other, so running them in `prange` is a data race and the result is only guaranteed to be sorted for tiny inputs. An odd-even transposition sort would be the usual way to parallelise it properly.

The repository description mentions OpenMP, CUDA and bitonic sort. Those are not in the notebook yet.

## Running it

```
pip install mpi4py numba numpy
```
Then open the notebook, or copy the cells into scripts.
