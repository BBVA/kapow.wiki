# Approved

1. Functions at /kapow/internal/client should have two parts: the first preparing the data to be send, and the second one performing the actual request (usually through Request family of functions at /kapow/internal/http)
2. Functions at /kapow/internal/client should normally have two tests:

  2.1. One testing the success result: Testing through the mock that the data has arrived correctly and that no error is returned.
  2.2. One testing the error condition: Testing that HTTP errors propagate to the caller. A standard 400 is sufficient.


# Discussion Pending

* Use the "It should..." technique for the part of the test name after *Test*
* Use the "XWhenYReturnZ" technique for the part of the test name after *Test*
* Introduce "testedFunctionName(param1, param2)" in all test errors