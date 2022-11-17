# Installation

[txds] requires python 3 (tested with python 3.8 and above).

Today we don't publish [txds] as a module to PyPI, so you will need to clone the repository in order to use the tool.

Assuming you are on the command line in the root of the repository, first install all of the python modules as listed in `requirements.txt`:

```
python -m pip install -r ./requirements.txt
```

# Running a network file

This library can be executed with arguments to simulate a particular network case (either three-phase or positive sequence). Today the two supported file types are RAW and glm file formats.

Note! This may take a while to execute the first time as everything gets derived/compiled. Subsequent executions should be much faster.

```
For three-phase distribution cases, run:
python src/run_solver.py $PATH-TO-GLM-FILE$
For transmission cases, run:
python src/run_solver.py $PATH-TO-RAW-FILE$
```

# Parameters

| Argument | Description |
| ----------- | ----------- |
| [case] | The case file itself is usually supplied last after any other argument and is always required. |
| `--outputfile ./output` | This will save network simulation results, including bus voltage and power production, with the specified file path and file name prefix, where the characters past the final path separator are considered the prefix. So in this case, `./output_voltage.csv` and `./output_power.csv` would be produced. |
| `--verbose` | This will print much more extensive network and simulation result information to standard out. |
| `--loadfactor 1.2` | This will multiply every real and reactive power for all loads by the supplied factor. |
| `--infeasibility` | This will perform infeasibility analysis on the network. This will allow you to simulate networks that are infeasible and determine where current injections are required. See the sources listed in the developer guide for more information. |
| `--tx_stepping` | This method can enable more robust convergence in large or difficult to solve networks. See the sources listed in the developer guide for more information. |
| `--debug` | This will perform extra checks during the simulation of model outputs. This should only be used during development. |

# Consuming [txds] as a library

[txds] can be consumed as any other python library if you wish to integrate into a larger tool. Running [txds] involves two primary steps, first is parsing or generating the relevant network to simulation and then executing powerflow. A simple example of this process is provided below:

```python
settings = PowerFlowSettings()

network = NetworkLoader(settings).from_file(case)

network.display()

powerflow = PowerFlow(network, settings)

results = powerflow.execute()

results.display()
```

While you normally would parse a network from a file, [txds] has a full object model for manipulating the network information, allowing you either you create the network programmatically or altering the network after it has been parsed.

It is also possible to create a graph representation of the network information utilizing the `GraphAnalyzer`. This module is only has basic functionality today, but a sample is included below:

```python
settings = PowerFlowSettings()

network = NetworkLoader(settings).from_file(case)

ga = GraphAnalyzer(powerflow.network)

G = ga.G

pos=nx.nx_agraph.graphviz_layout(G)

plt.figure(1,figsize=(15,10)) 

nx.draw(G, pos, with_labels=False, node_color=ga.node_color.values(), edge_color=[ga.edge_color[edge] for edge in G.edges()], width=4, connectionstyle='arc3, rad = 0.1')

nx.draw_networkx_labels(G, pos, ga.node_labels)
```