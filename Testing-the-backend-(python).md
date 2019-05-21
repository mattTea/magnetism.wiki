# pytest for unit tests

We have used `pytest` for our unit tests. We also use `pytest` to run splinter tests (see below).

## To add a new pytest test

* The file should be in the `tests` folder
* The filename for the test must be of the format `test_***.py` or `***_test.py`.
* The test needs to be within a `test_***` method within the file so that pytest will output a pass or fail. 

## Matchers

Pytest out of the box doesn't include built in matchers, but you can install libraries (similar to installing rspec in Ruby). We haven't done that yet with pytest, but we have run tests in the following way:

- `assert x == y` - this is useful for directly comparing strings. Also `assert x != y`
- `assert substring in string` - this is useful if you want to check just part of the string

You can also compare if two objects are the same: 
`object_1 is object_2` - we haven't tried this yet but this could be used to compare database results. This should invoke the `__repr__` of the db table to check whether both objects have the same representation. 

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

`splinter`
`pytest-splinter`

This allows splinter tests to be run from within pytest using the `pytest` or `pytest -r A` command.

## To add a new splinter test

These are the same rules as for pytest tests: 

* The file should be in the `tests` folder
* The filename for the test must be of the format `test_***.py` or `***_test.py`.
* The test needs to be within a `test_***` method within the file so that pytest will output a pass or fail. 

## Matchers

We have run tests in the following way:

-  `assert browser.is_text_present('Notation theory')` - check whether the expected content is on the webpage
