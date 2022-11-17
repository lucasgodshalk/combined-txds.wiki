
# Background

[txds] is designed to be an extensible library and tool for solve steady state power flow for both transmission and distribution grids, utilizing a uniform set of underlying models. In addition, it provides a general framework for solving optimization problems on top of powerflow and includes one optimization problem out of the box.

The powerflow simulation techniques utilized by [txds] are based on the following sources:
```
1. Pandey, A., Jereminov, M., Wagner, M. R., Bromberg, D. M., Hug, G., & Pileggi, L. (2018). Robust power flow and three-phase power flow analyses. IEEE Transactions on Power Systems, 34(1), 616-626.
2. Jereminov, M., Bromberg, D. M., Pandey, A., Wagner, M. R., & Pileggi, L. (2020). Evaluating feasibility within power flow. IEEE Transactions on Smart Grid, 11(4), 3522-3534.
3. Distribution System Modeling and Analysis 3rd ed by W. Kersting.
4. CMU 18762 Class Notes: Circuit Simulation and Optimization Methods: A Power Systems Perspective
5. Foster, E., Pandey, A., & Pileggi, L. (2022). Three-phase infeasibility analysis for distribution grid studies. Electric Power Systems Research, 212, 108486.
```

# Program Structure

[txds] can be thought of as several layered components all contained within a single library. 

### Component Models

At the center of the system are the models that describe how different components of the electrical system behave as part of the steady state power flow formulation. 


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