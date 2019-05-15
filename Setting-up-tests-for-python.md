# pytest for unit tests

The filename for the test must be of the format test_***.py or ***_test.py.

The test needs to be within a test_*** method within the file so that pytest will output a pass or fail. 

pytest can be configured to output a summary at the end of the tests. We are using pytest -r A which outputs all types of results in the summary. This can be changed. 

[Information on configuring pytest output](https://docs.pytest.org/en/latest/usage.html#detailed-summary-report)

The -r options accepts a number of characters after it, with a used above meaning “all except passes”.

Here is the full list of available characters that can be used:

* f - failed
* E - error
* s - skipped
* x - xfailed
* X - xpassed
* p - passed
* P - passed with output
* a - all except pP
* A - all

# Splinter for feature tests

To use splinter for feature tests, we have installed two pips:

splinter
pytest-splinter

This allows splinter tests to be run from within pytest. The filename for the test must be of the format test_***.py or ***_test.py.

The test needs to be within a test_*** method within the file so that pytest will output a pass or fail. 

