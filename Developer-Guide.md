
# Background

[txds] is designed to be an extensible library and tool for solve steady state power flow for both transmission and distribution grids, utilizing a uniform set of underlying models. In addition, it provides a general framework for solving optimization problems on top of powerflow and includes one optimization problem (Three-Phase Infeasibility Analysis aka TPIA) out of the box.

The powerflow simulation techniques utilized by [txds] are based on the following sources:
```
1. Pandey, A., Jereminov, M., Wagner, M. R., Bromberg, D. M., Hug, G., & Pileggi, L. (2018). Robust power flow and three-phase power flow analyses. IEEE Transactions on Power Systems, 34(1), 616-626.
2. Jereminov, M., Bromberg, D. M., Pandey, A., Wagner, M. R., & Pileggi, L. (2020). Evaluating feasibility within power flow. IEEE Transactions on Smart Grid, 11(4), 3522-3534.
3. Distribution System Modeling and Analysis 3rd ed by W. Kersting.
4. CMU 18762 Class Notes: Circuit Simulation and Optimization Methods: A Power Systems Perspective
5. Foster, E., Pandey, A., & Pileggi, L. (2022). Three-phase infeasibility analysis for distribution grid studies. Electric Power Systems Research, 212, 108486.
```

# Program Structure

[txds] can be thought of as as set of layered systems contained within a single library. 

### Component Models

At the center of the system are the models that describe how different components of the electrical system behave as part of the steady state power flow formulation. A model is effectively the combination of 1) the governing equations that model the device and 2) the attributes for every instance of a model (e.g. each unique load has its own values for real or reactive power consumption). These models are all included in a single underlying network that represents the entire topology of the grid being simulated. Most models simulate some physical component that exists on the electrical grid and are used for any powerflow simulation, but some models exclusively are used for optimization and are kept separate. 

### Stamping

'Stamping' is the process of translating the governing equations for models and transforming them into a set of linearized equations that can then be solved using a linear solver in the $Ax = b$ form. Unlike optimization libraries like Pyomo or JuMP where the entire optimization is formulated at once, models in [txds] instead individually provide their contributing equations as well as the mapping between the variables in those equations and the underlying index of that variable in the linearized form. 

This process is simplified because Kirchhoff's current law (KCL) governs the interactions between models and so most model equations are some function of the voltage of the bus(es) that they are connected to. The bus model itself tracks the variable indexes for bus voltage and other models simply reference them. Only models whose governing equations contain variables that are unique to that model are required to track indexes for those variables. This dynamic is explained in more detail later.

### Network Parsing

[txds] today can handle either .RAW files for transmission network definitions or .glm files for distribution network definitions. Note that in both cases the parsing and handling of these files in incomplete and only a partial set of features are implemented.

The .RAW file parsing is sourced from CMU 18762A (Amritanshu Pandey, Tim McNamara, and Naeem Turner Bandele) and ARPA-E Grid Optimization Challenge, but has no formalized library.

The .glm parsing code utilizes a higly customized version of the [ditto](https://github.com/NREL/ditto), with some additional translation to convert from ditto-defined models to [txds] models. 


# Model Construction

Incorporating a model into the simulator requires 3 primary steps. As mentioned before, the most important part of building a model is defining its governing equations. The AC steady-state equivalent of Kirchhoff's current law is effectively the shared 'language' of all components, and most model equations are some expression of current flow through the device. [txds] utilizes the [Sympy](https://www.sympy.org/) library in order to build equations, please refer to the Sympy docs for information on how to use it to build equations. Because [txds] fundamentally formulates power flow as an optimization problem, a model needs to supply equations in the form of [Lagrange multipliers / the Lagrange equation](https://en.wikipedia.org/wiki/Lagrange_multiplier). 

The core class for managing this is the `LagrangeSegment` class, and requires:

1) the lagrange equation itself 
2) the 'constants' of the equation, which are supplied by each model instance.
3) the list of primal variables ($V_r$, $V_i$, etc) 
4) the list of dual variables ($\lambda$'s). 
 
Crucially, one `LagrangeSegment` should be shared among all instances of the same model. 

The second step is creating a class that will hold the information about each model instance (e.g. the active power consumption of the load). This is just creating a standard python class in practice. 

Finally, there must be some method for loading the model information from an external source like a .glm file, creating the model instance, and adding them into the network. There are dedicated parsing classes for both .glm files and .RAW files that can be referenced for more information.

# Running tests

All tests utilize pytest and should already be included as part of the `requirements.txt` file from installation. In order to run tests:
```
export PYTHONPATH="./src:./test"

python -m pytest test/test_positiveseq.py
```

If you are using VS Code with the Python extension and want to run unit tests, you can add a `.env` file to the root of the repository with:

```
PYTHONPATH="./src:./test"
```

# Extending TPIA to be multi-period (TPIA-MP)

[txds] today offers support for running a Three-Phase Infeasibility Analysis, which formulates and solves an optimization problem regarding the minimun power injection needed for a distribution network to continue to operate in the face of a demand shortfall. While this logic is currently implemented here for a single time step at a time, it can be extended to address the related problem of the minimum such power generation installation to cover demand shortfalls over a period of time, what we refer to as Three-Phase Infeasibility Analysis - Multi Period (TPIA-MP). This can be done through the replacement of the TPIA objective function with a min-max function, where the maximum of the power injection requirements in each snapshot is minimized, in order to yield the minimum installed capacity of generation. The group developing [txds] is currently working on an extension of this codebase to support TPIA-MP, as well as some additional improvements to the simulation and optimization process, which will be made publicly available in the near future.