# pytest for unit tests

We have used `pytest` for our unit tests. We also use `pytest` to run splinter tests (see below).

## To add a new pytest test

* The file should be in the `tests` folder
* The filename for the test must be of the format `test_***.py` or `***_test.py`.
* The test needs to be within a `test_***` method within the file so that pytest will output a pass or fail. 

## Extra information

pytest can be configured to output a summary at the end of the tests. We are using `pytest -r A` which outputs all types of results in the summary. This can be changed. 

[Information on configuring pytest output](https://docs.pytest.org/en/latest/usage.html#detailed-summary-report)

> The -r options accepts a number of characters after it.
> Here is the full list of available characters that can be used:
> * f - failed
> * E - error
> * s - skipped
> * x - xfailed
> * X - xpassed
> * p - passed
> * P - passed with output
> * a - all except pP
> * A - all

# Splinter for feature tests

To use `splinter` for feature tests, we have installed two pips:

splinter
pytest-splinter

This allows splinter tests to be run from within pytest using the `pytest` or `pytest -r A` command.

## To add a new splinter test

These are the same rules as for pytest tests: 

* The file should be in the `tests` folder
* The filename for the test must be of the format `test_***.py` or `***_test.py`.
* The test needs to be within a `test_***` method within the file so that pytest will output a pass or fail. 