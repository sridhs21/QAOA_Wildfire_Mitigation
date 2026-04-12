# Wildfire Mitigation with QAOA

A quantum optimization pipeline that decides where to plant fire-retardant Toyon shrubs so that the fewest pairs of adjacent dry-brush cells remain connected, breaking up fuel clusters before a fire can spread. The problem is cast as a graph optimization problem and solved with a Quantum Approximate Optimization Algorithm (QAOA) circuit that runs on Qiskit simulators, qBraid environments, and real IBM hardware.

<table>
  <tr>
    <td align="center"><b>2D Risk & Fuel Map</b></td>
    <td align="center"><b>3D Scene (3×3 grid)</b></td>
  </tr>
  <tr>
    <td><img src="outputs/2D_3x3_simple_visualization.png" alt="2D risk map and fuel map with optimal Toyon placements marked in cyan" width="420"/></td>
    <td><img src="outputs/3D_3x3_2_shrubs_visualized_render.png" alt="3D PyVista render of the 3×3 grid: forest-green risk tiles, cyan Toyon trees, and dry bush markers" width="420"/></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><b>3D Scene: full challenge scale (10×10 grid, 10 Toyon plantings)</b></td>
  </tr>
  <tr>
    <td align="center"><img src="outputs/3D_10x10_visualized_render.png" alt="3D PyVista render of the full 10×10 hillside grid with 10 QAOA-selected Toyon placements" width="860"/></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><b>Benchmark Dashboard: balanced vs aggressive compilation, Aer vs Clifford</b></td>
  </tr>
  <tr>
    <td><img src="outputs/benchmark_result.png" alt="6-panel benchmark dashboard showing fire-break quality scores, circuit depth, 2-qubit gate count, approximation ratio, SPSA loss convergence, and strategy summary" width="860"/></td>
  </tr>
</table>

The 2D charts show the risk and fuel maps after a 3×3 Clifford run: the **Risk Map** (heat, darker red = higher adjacency risk) and the **Fuel Map** (green cells = dry brush, white = cleared), with cyan dots marking the QAOA-selected Toyon placements. The 3×3 3D render gives a spatial read of that same small solution. The full-scale 10×10 render above shows the pipeline operating at the target problem size (N=100 nodes, K=10 Toyon plantings), matching the exact specification from the challenge. The benchmark dashboard captures a matrix run across two compilation strategies (balanced opt-1 / aggressive opt-3) and two backends (Aer statevector / Clifford stabilizer), showing quality scores, compiled resource cost, and SPSA convergence side by side.

## Where to read next

Everything you need to understand, reproduce, and evaluate the work lives under [`docs/`](docs/). Start at the top of that list and walk down.

1. [Problem statement and cost function](docs/problem.md)
2. [QAOA circuit derivation](docs/qaoa.md)
3. [Code architecture and pipeline](docs/architecture.md)
4. [Running the benchmark](docs/running.md)
5. [Process log: what we tried and why](docs/process.md)
6. [Results and how to reproduce them](docs/results.md)

## Thirty second quick start

Install dependencies with `uv sync`, then run a small wildfire instance on the local Clifford simulator:

```bash
uv sync
uv run python src/main.py --problem wildfire --grid-rows 6 --grid-cols 6 --shrub-budget 6 --wildfire-seed 42
```

The run prints the random graph seed, the circuit depth, every optimizer iteration, and a final fire break score. A 2D risk map and a 3D PyVista scene open automatically unless you pass `--headless`.

For hardware runs, credentials, qBraid cloud mode, and matrix benchmarking, see [docs/running.md](docs/running.md).

## Repository map

```
src/
  main.py                      entry point and composition root
  Grid.py                      random graph and QAOA layer builder (the circuit the project now uses)
  problems/wildfire/           wildfire problem model, loss, and postprocessing
  problems/maxcut_problem/     a smaller benchmark used for comparison
  executors/                   Qiskit and qBraid execution backends
  optimizers/                  SPSA and SciPy optimization backends
  dashboard.py                 live matrix benchmarking view
  plot_wildfire_3d.py          standalone 3D scene renderer
results/                       captured run artifacts (images, summaries)
docs/                          the full writeup
assets/                        3D models used by the PyVista scene
```

## Team notes

The `src/GPTCircuit*.py` files are earlier circuit prototypes kept for reference. The active ansatz is the one built by `Grid.BuildQuantumCircuit` in [src/Grid.py](src/Grid.py), which [src/problems/wildfire/problem.py](src/problems/wildfire/problem.py) now calls.

---

*This project was originally submitted to the RPI Quantum Hackathon and the qBraid Quantum Challenge.*