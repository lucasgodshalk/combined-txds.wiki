# Getting Started

## Installation

Today we don't publish this library as a module to PyPI, so you will need to clone the [txds] repository in order to use the tool.

Assuming you are on the command line in the root of the repository, first install all of the python modules as listed in `requirements.txt`:

```
python -m pip install -r ./requirements.txt
```

## Running a network file

This library can be executed with arguments to simulate a particular network case (either three-phase or positive sequence). Today the two supported file types are RAW and glm file formats.

Note! This may take a while to execute the first time as everything gets derived/compiled. Subsequent executions should be much faster.

```
For three-phase distribution cases, run:
python src/run_solver.py $PATH-TO-GLM-FILE$
For transmission cases, run:
python src/run_solver.py $PATH-TO-RAW-FILE$
```

## Parameters

| Argument | Description |
| ----------- | ----------- |
| [case] | The case file itself is usually supplied last after any other argument and is always required. |
| `--outputfile ./output` | This will save network simulation results, including bus voltage and power production, with the specified file path and file name prefix, where the characters past the final path separator are considered the prefix. So in this case, `./output_voltage.csv` and `./output_power.csv` would be produced. |
| `--verbose` | This will print much more extensive network and simulation result information to standard out. |
| `--loadfactor 1.2` | This will multiply every real and reactive power for all loads by the supplied factor. |
| `--infeasibility` | This will perform infeasibility analysis on the network. This will allow you to simulate networks that are infeasible and determine where current injections are required.  |
| `--tx_stepping` | This method can enable more robust convergence in large or difficult to solve networks. |
| `--debug` | This will perform extra checks during the simulation of model outputs. This should only be used during development. |



