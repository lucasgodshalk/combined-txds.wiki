Blurb


## Running unit tests

In order to run tests:
```
export PYTHONPATH="./src:./test"

python -m pytest test/test_positiveseq.py
```

If you are using VS Code with the Python extension and want to run unit tests, you can add a `.env` file to the root of the repository with:

```
PYTHONPATH="./src:./test"
```